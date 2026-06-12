# Research: sources/gcc/libstdc++-v3/testsuite/std/format/fs_path.cc

## Purpose
Exercises the C++26 `std::formatter<std::filesystem::path>` behavior, including format-spec parsing, generic-path output, debug formatting, and invalid-encoding handling.

## Important APIs/Data Structures
Important APIs are `std::format`, `std::vformat`, `std::make_format_args`, `std::make_wformat_args`, `std::filesystem::path`, and the internal widening helper used by the `WFMT`/`WPATH` macros.

## Control Flow
`is_format_string_for` helpers validate accepted and rejected path format specs, `test_format` checks actual rendered output for four combinations of format-character type and path-character type, `test_format_invalid` covers malformed UTF input depending on `path::value_type`, and `main` runs the full matrix.

## Dependencies
It depends on `<filesystem>`, `<format>`, `testsuite_hooks.h`, UTF-8 execution charset settings, and platform-specific `path` separator/value-type behavior.

## Integration Points
This is a deep integration test across the formatting library and the filesystem path abstraction added in the newer standard mode.

## Risks
Expected output differs by platform path separator and by whether `path` stores `char` or wide code units, so cross-platform stability depends on those branches staying correct.

## Test/Build Signals
The `dg-do run { target c++26 }` directive and all `VERIFY` checks in the spec, format, and invalid-input helpers are the test/build signals.
