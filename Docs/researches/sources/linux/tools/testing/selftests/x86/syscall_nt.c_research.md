# Research: sources/linux/tools/testing/selftests/x86/syscall_nt.c

## Purpose
Verifies that the x86 syscall path handles the EFLAGS.NT bit safely and does not leak nested-task state across syscall return.

## Important APIs/Data Structures
Defines `sigtrap()` and `main()`, includes `helpers.h`, and uses raw syscall/instruction sequences plus signal handling for trap observation.

## Control Flow
`main()` installs a trap handler, manipulates flags to set NT around syscall execution, performs syscalls, and checks that execution returns with expected flags and no unexpected fault.

## Dependencies
Depends on x86 flag manipulation, syscall ABI, POSIX signals, and local x86 selftest helper definitions.

## Integration Points
Targets kernel syscall entry/exit flag sanitization and historical x86 NT behavior.

## Risks
The test is architecture- and privilege-rule-specific; unsupported flag manipulation or changed helper macros can convert a kernel regression into a local test failure.

## Test/Build Signals
Passing means the process completes without unexpected traps or flag-state mismatches; build requires `helpers.h` from the x86 selftest area.
