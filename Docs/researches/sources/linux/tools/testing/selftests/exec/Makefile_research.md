# Research: sources/linux/tools/testing/selftests/exec/Makefile

## Purpose
Build and staging rules for the exec subsystem selftests.

## Important APIs/Data Structures
Defines `TEST_PROGS`, `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, generated scripts/files, alignment variants for `load_address`, libcap linkage, and rules copying samples/check-exec helpers.

## Control Flow
The Makefile generates executable fixtures (`false`, `inc`, `set-exec`), script fixtures, `execveat` symlink/denatured variants, a subdirectory, and multiple PIE/static-PIE alignment binaries compiled with different max page sizes. It then delegates to kselftest `lib.mk`.

## Dependencies
Requires compiler/linker support for PIE/static PIE, libcap, kernel headers, sample check-exec sources, and shell utilities.

## Integration Points
Coordinates many independent exec ABI tests and their runtime fixtures.

## Risks
Static ASan or static PIE support varies by toolchain. Runtime tests depend on generated files being present in the execution directory.

## Test/Build Signals
Successful make produces all listed generated programs/files; individual runtime TAP/KTAP comes from the tests.
