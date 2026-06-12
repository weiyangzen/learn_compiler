# Research: sources/linux/drivers/gpu/drm/tests/drm_hdmi_state_helper_test.c

## Purpose
This file is a KUnit coverage suite for the DRM HDMI connector atomic state helpers. It builds a fully synthetic DRM device with a primary plane, CRTC, TMDS encoder, HDMI connector, and canned EDID data, then exercises HDMI atomic check, reset defaults, mode validation, TMDS character-rate fallback, color-format selection, broadcast RGB policy, and infoframe programming.

## Important APIs/data structures
- `struct drm_atomic_helper_connector_hdmi_priv` embeds the mock `drm_device`, plane, CRTC, encoder, connector, current EDID pointer/length, and an `hdmi_update_failures` counter used by infoframe tests.
- `__connector_hdmi_init()` and its wrappers create the mock pipeline, initialize HDMI connector state through `drm_connector_init_with_ddc()`, `drm_connector_attach_encoder()`, `drm_connector_attach_hdmi_properties()`, and seed modes from EDID.
- `dummy_connector_helper_funcs` wires `.atomic_check = drm_atomic_helper_connector_hdmi_check`, `.get_modes = dummy_connector_get_modes`, and `.mode_valid = drm_hdmi_connector_mode_valid`.
- Test-only `struct drm_connector_hdmi_funcs` variants accept infoframes, reject all TMDS rates, reject rates above 100 MHz, or reject specific AVI/HDR/audio infoframe writes.
- The suite relies on EDID arrays from `drm_kunit_edid.h` to model DVI-only, HDMI RGB, YUV/deep-color, HDR, TMDS-limited, and 4K/YUV420-capable displays.

## Control flow
Setup allocates a KUnit device, DRM device, plane, CRTC, encoder, connector, HDMI properties, and EDID-derived modes. Atomic-check tests typically pick a preferred mode, open a `drm_modeset_acquire_ctx`, build an atomic state, set connector/CRTC routing, adjust connector properties or requested bpc, run `drm_atomic_check_only()`, and inspect the committed or checked connector state. Reset tests inspect initial connector state immediately after initialization. Mode-valid tests re-probe modes under different TMDS validators and EDID clocks. Infoframe tests enable the connector, force a CRTC mode change, optionally attach encoder helper callbacks, run check/commit, and use `hdmi_update_failures` to detect rejected infoframe writes.

## Dependencies
The file depends on DRM atomic core, atomic state helper, HDMI helper/state helper, probe helper, EDID parsing, KUnit DRM helper allocation APIs, and the private internal header `../drm_crtc_internal.h`. It also depends on the test EDID blobs in `drm_kunit_edid.h` and on kernel KUnit registration through `kunit_test_suites()`.

## Integration points
It validates the public behavior expected by HDMI drivers using `drm_atomic_helper_connector_hdmi_check()`, `__drm_atomic_helper_connector_hdmi_reset()`, `drm_hdmi_connector_mode_valid()`, `drm_atomic_helper_connector_hdmi_update_infoframes()`, and `drm_atomic_helper_connector_hdmi_update_audio_infoframe()`. The synthetic encoder helper mirrors how a real encoder would program infoframes during atomic enable.

## Risks
The tests are sensitive to EDID fixture semantics, preferred-mode ordering, and the exact HDMI fallback policy for bpc, output format, and TMDS rate. Error handling uses explicit `-EDEADLK` retry loops; any new lock acquisition path must preserve those retry expectations. The reportable failure counter only observes errors through the test encoder helper, so a missing helper attachment can turn a negative-path test into a no-op.

## Test/build signals
The file registers four KUnit suites: `drm_atomic_helper_connector_hdmi_check`, `drm_atomic_helper_connector_hdmi_reset`, `drm_atomic_helper_connector_hdmi_mode_valid`, and `drm_atomic_helper_connector_hdmi_infoframes`. A successful build requires KUnit plus DRM KMS helper and HDMI helper test support. Passing tests signal stable HDMI state defaults, mode filtering, TMDS/bpc/format selection, and infoframe update behavior.
