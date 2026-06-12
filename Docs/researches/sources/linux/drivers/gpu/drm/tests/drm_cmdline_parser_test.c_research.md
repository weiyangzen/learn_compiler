# Research: sources/linux/drivers/gpu/drm/tests/drm_cmdline_parser_test.c

## Purpose
This file contains broad KUnit coverage for DRM video command-line parsing. It validates force flags, resolution syntax, CVT/reduced blanking flags, bpp, refresh, interlace, margins, named modes, rotation/reflection options, TV margins, panel orientation, invalid strings, and TV mode options.

## Important APIs/Data Structures
- `drm_mode_parse_command_line_for_connector()` is the function under test throughout the file.
- `struct drm_cmdline_mode` is filled by every test and checked field-by-field.
- Static connectors model no connector, HDMI, and DVI cases so the `D` force flag can distinguish digital connectors.
- `struct drm_cmdline_invalid_test` parameterizes invalid command lines and expected parse failure.
- `struct drm_cmdline_tv_option_test` parameterizes TV standard names, expected analog modes, and `enum drm_connector_tv_mode` values.
- `drm_cmdline_parser_tests` registers the full list of KUnit cases and parameterized cases.

## Control Flow
Most tests create an empty `drm_cmdline_mode`, pass a literal command-line string and connector to the parser, assert parse success, and then check the relevant fields such as `specified`, resolution, refresh, bpp, `rb`, `cvt`, `interlace`, `margins`, `force`, rotation/reflection, TV margins, or panel orientation. The invalid parameterized test expects parsing to fail for malformed resolution, misplaced bpp/refresh/force tokens, duplicate rotation, unknown options, and bad TV options. The TV-option parameterized test creates the expected analog mode, parses a TV command line, and compares parsed resolution, interlace, and TV mode.

## Dependencies
The file depends on DRM connector definitions, DRM mode helpers for analog NTSC/PAL modes, DRM KUnit helpers for mode cleanup actions, and KUnit parameter/assertion infrastructure.

## Integration Points
The suite `drm_cmdline_parser` protects the parser used by DRM drivers and fb/video command-line handling. It also feeds higher-level client modeset behavior tested in `drm_client_modeset_test.c`, which relies on correctly populated `struct drm_cmdline_mode` fields.

## Risks
The tests encode parser grammar expectations very tightly; intended grammar changes require coordinated updates across many cases. There is a duplicated `.name = "res_bad_bpp"` initializer in one invalid-test entry, which is harmless for the intended value but is a maintenance smell. Most tests use a no-op connector, so connector-specific parsing is limited to the digital force-flag cases. Literal strings make coverage clear but can miss combinations not explicitly enumerated.

## Test/Build Signals
Build signals include compilation with DRM modes, connector, and KUnit helper APIs. Runtime success means all valid grammar variants parse into expected `drm_cmdline_mode` fields, invalid strings are rejected, and TV-mode options map to the correct TV mode enum and analog timing.
