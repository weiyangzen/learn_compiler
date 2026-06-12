# Research: sources/llvm-project/libcxx/test/libcxx-03/input.output/file.streams/fstreams/filebuf/traits_mismatch.verify.cpp

## Purpose
This file negative compile-test that `std::basic_filebuf` requires its traits type to use the same character type as the stream character type. It belongs to the iostream and stream behavior portion of the requested subset.

Source intent cues:
- <fstream>
- template<class charT, class traits = char_traits<charT>>
- class basic_filebuf;
- The char type of the stream and the char_type of the traits have to match

## Important APIs/Data Structures
- standard API references: `std::basic_filebuf`, `std::char_traits`.

Observed includes:
- `fstream`

## Control Flow
The source is compile-oriented: declarations and template instantiations at namespace scope are enough to exercise the behavior under test.

## Dependencies
Included headers/local helpers: `fstream`.
Lit directives and feature gates: `// UNSUPPORTED: no-wide-characters`.

## Integration Points
Integrates with the libc++ lit verify pipeline for iostream and stream behavior; it protects compile-time contracts and diagnostic guarantees.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.

## Test/Build Signals
This is a verify test: success means compilation emits the expected diagnostics and no unexpected diagnostics. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- // UNSUPPORTED: no-wide-characters
