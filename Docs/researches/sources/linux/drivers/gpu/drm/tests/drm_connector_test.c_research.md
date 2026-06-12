# Research: sources/linux/drivers/gpu/drm/tests/drm_connector_test.c

## Purpose

This file is a broad KUnit regression suite for DRM connector initialization, dynamic connector registration, HDMI connector policy, TV-mode name parsing, HDMI property names, broadcast RGB property attachment, and HDMI TMDS clock computation. It uses a mocked DRM device plus a dummy I2C DDC adapter to exercise connector helper APIs without real display hardware.

## Important APIs and Data Structures

- `struct drm_connector_init_priv` owns the test `struct drm_device`, `struct drm_connector`, and dummy `struct i2c_adapter`.
- `dummy_funcs` and `dummy_dynamic_init_funcs` provide connector callbacks through DRM atomic helper reset, duplicate-state, and destroy-state functions; the dynamic variant also supplies `drm_connector_cleanup`.
- `dummy_hdmi_funcs` supplies AVI and HDMI infoframe clear/write callbacks needed by HDMI connector initialization.
- `drm_test_connector_init()` allocates a KUnit device and DRM device, registers the dummy DDC adapter, and registers an adapter cleanup action.
- The primary exercised APIs are `drmm_connector_init()`, `drm_connector_init()`, `drm_connector_cleanup()`, `drm_connector_dynamic_register()`, `drmm_connector_hdmi_init()`, `drm_get_tv_mode_from_name()`, `drm_hdmi_connector_get_broadcast_rgb_name()`, `drm_hdmi_connector_get_output_format_name()`, `drm_connector_attach_broadcast_rgb_property()`, and `drm_hdmi_compute_mode_clock()`.
- Parameter tables cover all connector types for generic init, valid and invalid HDMI connector types, YUV420 format policy combinations, TV mode names, broadcast RGB names, output format names, and YUV420-capable CEA VICs.

## Control Flow

The file defines multiple independent KUnit suites and registers them together with `kunit_test_suites()`. Most suites allocate a fresh mocked DRM device through `drm_test_connector_init()` and then call one connector API under a focused state setup. Generic managed connector tests check normal init, NULL DDC, and every known connector type. Dynamic connector tests split initialization from registration and verify list membership, mode-object allocation, cleanup, deferred registration, sysfs names, and debugfs presence.

The HDMI initialization tests call `drmm_connector_hdmi_init()` with combinations of vendor/product strings, connector types, output formats, YUV420 allowance, and maximum bits-per-component. After successful init they inspect connector properties, default property values, and connector state fields. Name helper tests use table-driven KUnit parameters and compare returned strings or negative/null invalid cases. HDMI clock tests obtain CEA modes with `drm_kunit_display_mode_from_cea_vic()` and check TMDS rates for RGB, YUV420, YUV422, higher bpc, and doubled-clock modes.

## Dependencies

The test includes DRM connector, EDID, file, modes, HDMI helper, atomic state helper, KUnit helper, and internal CRTC headers. It also depends on Linux I2C registration through a dummy `i2c_algorithm`. Several tests rely on DRM mode configuration side effects such as sysfs/debugfs registration and property creation on the mocked device.

## Integration Points

The suite validates public and internal DRM connector behavior at the boundary where display drivers create connectors. It integrates with DRM managed-resource cleanup (`drmm_*` APIs), connector object registration, KUnit display mode construction, HDMI property attachment, and mode-config property lookup. Failures here would signal regressions visible to display drivers that initialize connectors, expose sysfs/debugfs nodes, advertise HDMI capabilities, or compute TMDS character rates.

## Risks

The tests are sensitive to connector type enum changes, HDMI helper policy changes, property defaults, and exact fixed clock-rate formulas. Dynamic registration tests depend on mocked mode-object and registration state matching DRM core assumptions. The dummy DDC adapter returns successful transfers without modeling EDID data, so the suite guards initialization behavior rather than full probe behavior. HDMI string length checks also depend on fixed `DRM_CONNECTOR_HDMI_VENDOR_LEN` and `DRM_CONNECTOR_HDMI_PRODUCT_LEN` constants.

## Test and Build Signals

The file registers suites named `drmm_connector_hdmi_init`, `drmm_connector_init`, `drm_connector_dynamic_init`, `drm_connector_dynamic_register_early`, `drm_connector_dynamic_register`, `drm_connector_attach_broadcast_rgb_property`, `drm_get_tv_mode_from_name`, `drm_test_connector_hdmi_compute_mode_clock`, `drm_hdmi_connector_get_broadcast_rgb_name`, and `drm_hdmi_connector_get_output_format_name`. Build signals include successful compilation against DRM connector, HDMI, KUnit helper, and internal CRTC headers. Runtime signals are KUnit expectations around return codes, property attachment, list/object state, sysfs/debugfs names, and exact HDMI clock outputs.
