# Research: sources/linux/tools/perf/util/pfm.h

## Purpose
`pfm.h` exposes the optional libpfm4 parser and listing hooks while providing harmless stubs when perf is built without libpfm.

## Important APIs/Data Structures
- `parse_libpfm_events_option()` is the parse-options callback for libpfm event strings.
- `print_libpfm_events()` contributes libpfm events to perf event listing output.
- The declarations depend on `struct print_callbacks` and `struct option`.

## Control Flow
When `HAVE_LIBPFM` is defined, callers link to the implementations in `pfm.c`. Otherwise, inline stubs ignore all arguments, return success for parsing, and print nothing.

## Dependencies
- `print-events.h` for callback definitions.
- `<subcmd/parse-options.h>` for command-line option callback shape.
- `<linux/compiler.h>` for `__maybe_unused` in the no-libpfm branch.

## Integration Points
- Allows event parsing and `perf list` code to call libpfm hooks unconditionally.
- Keeps non-libpfm builds source-compatible without scattering preprocessor checks through callers.

## Risks
- The no-libpfm parser stub returns success without adding events, so callers must only wire it to options that are meaningful under the build configuration.
- API changes in `print_callbacks` or parse-options must be reflected here and in `pfm.c`.

## Test/Build Signals
- Two build configurations matter: with `HAVE_LIBPFM` for real integration, and without it for stub compilation.
- Runtime no-libpfm behavior should not advertise or emit libpfm events.
