# Research: sources/gcc/libstdc++-v3/testsuite/std/format/arguments/args_neg.cc

## Purpose
Provides negative compile coverage for invalid `std::make_format_args` usage after the runtime-format-string changes in P2905R2.

## Important APIs/Data Structures
Important APIs are `std::make_format_args` and the custom `std::formatter<Y>` whose `format` member takes a non-const `Y&`, making `const Y` intentionally invalid.

## Control Flow
The file defines `test_rval`, `test_missing_specialization`, and `test_const_arg`, each containing one expression annotated with `dg-error` expectations so the test passes only if the compiler diagnoses the misuse.

## Dependencies
It only includes `<format>` and uses testsuite `dg-error` and `dg-prune-output` directives.

## Integration Points
This is part of the format-argument constraint coverage, ensuring libstdc++ rejects lifetime-unsafe rvalues and unsupported formatter specializations.

## Risks
The test depends on diagnostic locations and message substrings, which can be brittle across compiler wording changes even when semantics stay correct.

## Test/Build Signals
The build signal is compile failure in the annotated spots with matching diagnostics rather than successful execution.
