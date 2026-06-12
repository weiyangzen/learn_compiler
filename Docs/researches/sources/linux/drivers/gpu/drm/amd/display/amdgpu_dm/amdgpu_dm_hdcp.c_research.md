# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_hdcp.c

## Purpose

`amdgpu_dm_hdcp.c` connects AMDGPU Display Manager to the HDCP module, PSP secure services, DRM content-protection properties, DDC/AUX transport, and a sysfs SRM persistence interface. It owns per-link HDCP work structures, translates stream configuration into `mod_hdcp` link/display descriptors, processes HDCP events asynchronously, and updates DRM connector content-protection state based on encryption status.

## Important APIs/Data Structures

- Public entry points:
  - `hdcp_create_workqueue()`
  - `hdcp_destroy()`
  - `hdcp_update_display()`
  - `hdcp_reset_display()`
  - `hdcp_handle_cpirq()`
- Transport callbacks registered into `mod_hdcp_ddc_funcs`:
  - `lp_write_i2c()`, `lp_read_i2c()`
  - `lp_write_dpcd()`, `lp_read_dpcd()`
  - `lp_atomic_write_poll_read_i2c()`, `lp_atomic_write_poll_read_aux()`
- PSP SRM helpers:
  - `psp_get_srm()`
  - `psp_set_srm()`
  - sysfs bin attribute callbacks `srm_data_read()` and `srm_data_write()`
- Work handlers:
  - `event_callback()`
  - `event_watchdog_timer()`
  - `event_cpirq()`
  - `event_property_update()`
  - `event_property_validate()`
- CP PSP callbacks:
  - `update_config()`
  - `enable_assr()`

The central structure is `struct hdcp_workqueue` from the header. Each link has work items, a mutex, `mod_hdcp` state, display/link descriptors, connector references, encryption status, and saved content-protection metadata. The first element also owns the SRM buffers and sysfs bin attribute.

## Control Flow

`hdcp_create_workqueue()` allocates one `hdcp_workqueue` per DC link, allocates SRM buffers, initializes all work items and mutexes, fills `mod_hdcp_config` with PSP and DDC callbacks, registers CP PSP callbacks, and creates `/sys/class/drm/card*/device/hdcp_srm`.

When DC/CP PSP reports stream configuration, `update_config()` either removes a display when DPMS is off or builds `mod_hdcp_link` and `mod_hdcp_display` fields from the connector, sink, link, and stream encoder configuration. It then calls `mod_hdcp_add_display()` and schedules output processing.

When userspace requests content protection, `hdcp_update_display()` stores a connector reference, applies SRM if needed, sets `mod_hdcp` display/link adjustments for HDCP type 0 or type 1, controls locality-check behavior from DC capabilities/debug flags, starts validation work, and calls `mod_hdcp_update_display()`. Disabling content protection marks encryption off, cancels validation, and requests authentication disable.

`process_output()` is the common dispatcher for `mod_hdcp_output`: it schedules or cancels callback/watchdog delayed work and queues property validation. HDCP module events are then driven by delayed callback, watchdog, and CPIRQ workers under the per-link mutex.

`event_property_validate()` queries `mod_hdcp` encryption status for each connector and queues `property_update_work` when status changes. `event_property_update()` waits for pending connector commits, then updates DRM's content-protection property to `ENABLED` or `DESIRED` according to the HDCP content type and encryption status.

SRM write flow copies partial sysfs writes into `srm_temp`, tries `psp_set_srm()` with the cumulative size, and only promotes to the saved SRM buffer when PSP accepts it. SRM read flow calls `psp_get_srm()` and copies the requested range.

## Dependencies

This file depends on the AMD display HDCP module (`mod_hdcp`), PSP HDCP/DTM trusted applications (`psp_hdcp_invoke()`, `psp_dtm_invoke()`), DRM HDCP property helpers, DC DDC/AUX helpers from `dm_helpers`, and AMDGPU connector/link objects.

It also uses Linux workqueues, delayed work, mutexes, sysfs bin attributes, connector reference counting, and DRM modeset locking.

## Integration Points

- CP PSP stream-management code receives `cp_psp->funcs.update_stream_config = update_config` and `cp_psp->funcs.enable_assr = enable_assr`.
- `mod_hdcp` calls use the DDC/AUX transport callbacks to reach HDMI/DP receivers.
- DRM property integration happens through `drm_hdcp_update_content_protection()`.
- PSP SRM persistence is exposed as the `hdcp_srm` sysfs bin file on the DRM device.
- DC link capabilities and debug flags decide HDCP 2 locality-check mode and DTM v3 support.

## Risks

- Connector references are retained in per-link arrays and must be released on display removal, reset, and destroy paths.
- Work cancellation order matters: delayed workers can observe connector state, DRM commits, PSP state, and `mod_hdcp` state.
- `event_property_update()` holds DRM connection mutex and HDCP mutex while waiting for commit completion; lock ordering and timeout behavior are important.
- SRM sysfs writes are partial by design, so PSP failures before the final chunk are expected; changes to error handling could break userspace loading.
- `link_lock()` locks all per-link mutexes using `work->max_link`; callers rely on the first workqueue element carrying the shared `max_link`/SRM state.
- PSP shared buffers are reused for TA commands, so command size and initialization checks are critical.

## Test/Build Signals

- Build signals include successful linkage with HDCP, PSP, DRM HDCP helper, and DC helper symbols.
- Runtime signals include creation of the `hdcp_srm` sysfs file, successful SRM read/write on systems with initialized HDCP TA, and correct content-protection transitions on connector property changes.
- CPIRQ and watchdog paths should be tested with DP/HDMI HDCP-capable sinks, including unplug/replug and MST connector destruction/recreation.
- Suspend/resume should validate saved SRM reuse and content-protection property recovery.
