# Research: sources/llvm-project/libc/include/stdlib.yaml

## Purpose
`sources/llvm-project/libc/include/stdlib.yaml` is the YAML contract for generating LLVM libc's `stdlib.h` public header. It records standards coverage (`stdc`) and declares 3 macros, 13 types, 0 enums, 0 objects, and 49 functions for the header generator.

## Important APIs/Data Structures
Important local declarations include macros `NULL`, `EXIT_SUCCESS`, `EXIT_FAILURE`, types `__atexithandler_t`, `__qsortcompare_t`, `__qsortrcompare_t`, `__search_compare_t`, `constraint_handler_t`, `div_t`, `ldiv_t`, `lldiv_t`, `locale_t`, `rsize_t`, and 3 more, objects none declared locally, and functions `_Exit`, `a64l`, `abort`, `abs`, `at_quick_exit`, `atexit`, `atof`, `atoi`, `atol`, `atoll`, `bsearch`, `div`, `exit`, `getenv`, and 35 more. Representative function signatures in the spec are `_Exit` -> `_Noreturn void` with 1 argument(s); `a64l` -> `long` with 1 argument(s); `abort` -> `_Noreturn void` with 1 argument(s); `abs` -> `int` with 1 argument(s); `at_quick_exit` -> `int` with 1 argument(s); `atexit` -> `int` with 1 argument(s); `atof` -> `double` with 1 argument(s); `atoi` -> `int` with 1 argument(s); `atol` -> `long` with 1 argument(s); `atoll` -> `long long` with 1 argument(s).

## Control Flow
The control flow is declarative: libc's header generation reads the `header`, standards, macro, type, object, enum, and function sections, then emits the public C declarations and required include fragments. There is no executable branch logic in this file; ordering and per-symbol metadata drive generated output.

## Dependencies
Dependencies are macro fragments `null-macro.h`, `stdlib-macros.h`. Function declarations depend on matching libc entrypoint implementations and ABI-compatible type definitions.

## Integration Points
This spec integrates with the libc include build as the authoritative source for `stdlib.h`. Entrypoint tables, tests, and downstream users include the generated header rather than this YAML directly, so symbol names and standards tags here must stay aligned with implementation availability.

## Risks
Risks include function signatures or argument qualifiers drifting from implementations, macro fragment mismatches, type-provider mismatches across targets, and standards tags exposing or hiding declarations under the wrong feature profile.

## Test/Build Signals
Build signals are successful YAML parsing and generation of `stdlib.h` plus compilation of users that include it. Test signals include header self-inclusion, standards/feature-profile checks, ABI signature checks for declared functions, and libc entrypoint tests for the functions named in this spec.
