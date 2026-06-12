# Research: sources/linux/drivers/gpu/drm/tests/drm_probe_helper_test.c

## Purpose
This KUnit suite tests `drm_connector_helper_tv_get_modes()` for analog TV connectors. It verifies that supported/default/cmdline TV modes produce the expected probed mode list and preferred-mode ordering.

## Important APIs/data structures
- `struct drm_probe_helper_test_priv` stores the mock DRM device, fake device, and a test connector.
- `struct drm_connector_helper_tv_get_modes_test` parameterizes supported TV mode bitmasks, default mode, optional command-line override, and expected mode constructor functions.
- `TV_MODE_TEST` and `TV_MODE_TEST_CMDLINE` build concise parameter table entries for PAL/NTSC combinations.
- The connector uses default atomic connector state callbacks and an otherwise empty helper table.

## Control flow
Suite init creates a fake DRM device and initializes a connector. Each parameterized test optionally marks a command-line TV mode, creates TV mode properties, attaches the TV mode property to the connector with a default value, locks `mode_config.mutex`, calls `drm_connector_helper_tv_get_modes()`, counts probed modes, and compares the first two modes to expected generated analog modes. The first mode is expected to be preferred.

## Dependencies
The file depends on DRM connector and mode APIs, atomic state helpers, probe helper APIs, KUnit, and the shared DRM KUnit helpers.

## Integration points
The suite links analog TV mode constructors to connector probing policy. It validates how driver-supported TV mode bitmasks, default property values, and kernel command-line overrides shape the connector's `probed_modes` list.

## Risks
Only the first two expected modes are compared, matching the current PAL/NTSC scope. Additional analog TV modes or changed list ordering would require expanding the parameter model and assertions.

## Test/build signals
The KUnit suite name is `drm_connector_helper_tv_get_modes`. Passing tests signal that no-supported-mode, PAL-only, NTSC-only, dual-mode default, and command-line override cases produce the expected mode counts and preferred ordering.
