# Research: sources/linux/tools/testing/selftests/ptrace/Makefile

## Purpose
Build recipe for ptrace selftests, enabling C99, pthreads, kernel headers, and the generated ptrace test binaries.

## Important APIs/Data Structures
Important make variables/rules: `CFLAGS` = `-std=c99 -pthread -Wall $(KHDR_INCLUDES)`; `TEST_GEN_PROGS` = `get_syscall_info set_syscall_info peeksiginfo vmaccess get_set_sud`.

## Control Flow
Make expands the listed variables, builds or installs the named generated programs/scripts, and delegates common targets to the included selftest make infrastructure.

## Dependencies
ptrace API and tracee stop semantics, pthread support.

## Integration Points
Integrated into the ptrace selftest suite and exercises tracer/tracee behavior visible through kernel ptrace requests.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful make expansion of the listed test programs/files and inclusion of the shared selftest rules. Runtime signals come from the programs or scripts this recipe registers.
