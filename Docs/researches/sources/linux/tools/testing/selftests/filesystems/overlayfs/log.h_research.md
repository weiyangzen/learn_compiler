# Research: sources/linux/tools/testing/selftests/filesystems/overlayfs/log.h

## Purpose
This header provides small logging macros used by overlayfs selftests.

## Important APIs/Data Structures
Macros include `pr_msg`, `pr_p`, `pr_err`, `pr_fail`, and `pr_perror`. They route messages through `ksft_print_msg()` or `ksft_test_result_fail()` and return integer failure values for expression-style use.

## Control Flow
There is no runtime control flow beyond macro expansion. `pr_perror()` formats errno through `%m` by composing `pr_p()` with `pr_err()`.

## Dependencies
It depends on kselftest logging functions being visible to translation units that include the header.

## Integration Points
`dev_in_maps.c` uses these macros to report parse, syscall, and mismatch failures.

## Risks
Because these are macros, arguments can be evaluated in caller context and should avoid side effects. The include guard name references timens, which is cosmetic but potentially confusing.

## Test/Build Signals
The header has no standalone tests; build success of overlayfs selftests confirms macro compatibility.
