# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_hdcp.h

## Purpose

`amdgpu_dm_hdcp.h` declares the AMDGPU DM HDCP workqueue object and the public HDCP lifecycle/event functions used by Display Manager and CP PSP integration code. It defines the shared state container that ties together DRM connectors, HDCP module state, PSP SRM storage, and asynchronous work.

## Important APIs/Data Structures

- `struct hdcp_workqueue` contains:
  - work items for CPIRQ, DRM property updates, HDCP callbacks, watchdog, and property validation;
  - per-display `amdgpu_dm_connector` pointers indexed by DRM connector index;
  - a mutex protecting per-link HDCP state;
  - `mod_hdcp`, `mod_hdcp_output`, `mod_hdcp_display`, and `mod_hdcp_link` objects;
  - per-display encryption status, content-protection state, and HDCP content type caches;
  - `max_link`;
  - SRM buffers, version/size, and sysfs `bin_attribute`.
- Public functions:
  - `hdcp_create_workqueue(struct amdgpu_device *adev, struct cp_psp *cp_psp, struct dc *dc)`
  - `hdcp_destroy(struct kobject *kobj, struct hdcp_workqueue *work)`
  - `hdcp_update_display(...)`
  - `hdcp_reset_display(...)`
  - `hdcp_handle_cpirq(...)`

## Control Flow

The header only declares interfaces. Expected lifecycle is create during DM/HDCP setup, update or reset per display as stream/content-protection state changes, handle CPIRQ events from interrupt paths by scheduling work, and destroy during teardown.

## Dependencies

The header depends on `mod_hdcp.h`, `hdcp.h`, `dc.h`, `dm_cp_psp.h`, and `amdgpu.h`. It forward-declares several HDCP and PSP types but includes enough definitions for the embedded `mod_hdcp` objects.

## Integration Points

- DM connector and atomic paths use `hdcp_update_display()` and saved property arrays to keep HDCP state across display changes.
- HPD/IRQ paths can call `hdcp_handle_cpirq()`.
- Driver init/teardown call `hdcp_create_workqueue()` and `hdcp_destroy()`.
- CP PSP code is connected through the `cp_psp` object passed at creation.

## Risks

- Arrays are sized by `AMDGPU_DM_MAX_DISPLAY_INDEX`; connector indices must remain within that bound.
- The structure mixes per-link fields with SRM fields effectively owned by the first allocated element, so callers must preserve that allocation model.
- Embedded work structs require explicit cancellation before freeing.
- Connector pointer ownership depends on DRM reference get/put discipline in the implementation.

## Test/Build Signals

- Compile coverage confirms all embedded HDCP/DC/PSP types are available.
- Runtime coverage is indicated by successful HDCP workqueue creation, stable connector reference handling across plug/unplug, and correct teardown with no pending work or leaked connector references.
