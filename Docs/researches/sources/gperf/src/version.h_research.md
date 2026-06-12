# Research: sources/gperf/src/version.h

## Purpose
`version.h` exposes the program version string shared across the CLI and generated-output banner code.

## Important APIs/data structures
- `extern const char *version_string;`: the only declaration in the file.

## Control flow
This header has no runtime logic. Other modules include it to read `version_string` when printing help/version output or stamping generated source.

## Dependencies
- No project dependencies beyond the definition supplied by `version.cc`.

## Integration points
- `options.cc` uses `version_string` in `--version` output and debug startup logging.
- `output.cc` uses `version_string` in the generated file banner comment.

## Risks
- The version is a raw global pointer rather than a constexpr-like compile-time constant, so it depends on exactly one definition existing in the program.
- The file is intentionally minimal; any future attempt to attach more version metadata here would change a very stable interface used widely.

## Test/build signals
- Build signal is simply successful linkage against `version.cc`.
- A minimal regression test is that `--version` output and the generated source banner agree on the same string.
