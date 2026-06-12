# Research: sources/linux/tools/testing/selftests/powerpc/flags.mk

## Purpose
Defines common compiler flags and exported git-version metadata for PowerPC selftests.

## Important APIs/Data Structures
Sets `GIT_VERSION` from `git describe` when absent, exports it, and assigns `CFLAGS` to GNU99, optimization, warnings-as-errors, git-version define, PowerPC include path, and `USERCFLAGS`.

## Control Flow
Make conditionals run at parse time, then child Makefiles inherit exported `CFLAGS` and `GIT_VERSION`.

## Dependencies
Depends on GNU make, optional `git`, `selfdir` from the selftest framework, and the local `powerpc/include` directory.

## Integration Points
Included by top-level and subdirectory PowerPC Makefiles to keep compilation flags consistent.

## Risks
`-Werror` can turn compiler-version warnings into build failures. Overwriting `CFLAGS` can surprise sub-Makefiles that expected earlier additions unless included in the intended order.

## Test/Build Signals
Build commands should show GNU99/O2/include/git-version flags. Failures commonly surface as warning-as-error or missing include-path problems.
