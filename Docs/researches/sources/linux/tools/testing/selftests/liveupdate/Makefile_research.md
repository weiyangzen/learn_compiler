# Research: sources/linux/tools/testing/selftests/liveupdate/Makefile

## Purpose
Builds liveupdate selftest binaries and helper objects, including extended kexec/session utilities.

## Important APIs/Data Structures
Defines `LIB_C`, `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_FILES`, `LIB_O`, `TEST_O`, generated dependency files, and `EXTRA_CLEAN`.

## Control Flow
Includes `../lib.mk`, adds kernel header and warning CFLAGS, compiles library objects, links generated programs against `luo_test_utils.o`, includes `.d` dependency files, and registers outputs for cleanup.

## Dependencies
Depends on `lib.mk`, kernel headers through `KHDR_INCLUDES`, the listed C sources implied by variables, and `do_kexec.sh`.

## Integration Points
Connects liveupdate tests to the common kselftest build/run/install framework.

## Risks
Object names are derived from generated program names and depend on matching source files. Dependency generation must stay in sync with output paths.

## Test/Build Signals
Successful build creates `liveupdate`, `luo_kexec_simple`, `luo_multi_session`, library objects, and `.d` files; clean removes all registered artifacts.
