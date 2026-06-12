# Research: sources/linux/tools/testing/selftests/timens/exec.c

## Purpose
Checks that time namespace offsets survive fork/exec boundaries and that the parent remains outside the new namespace until joining.

## Important APIs/Data Structures
Uses `OFFSET`, `_gettime`, `_settime`, `unshare_timens`, `fork`, `execve`, `waitpid`, and kselftest/log helpers.

## Control Flow
Without arguments, main records current monotonic time, unshares a future time namespace, sets an offset, verifies the parent still sees old time, forks a child, verifies the child sees offset time, then execs itself with the expected timestamp. Argument mode validates the post-exec time.

## Dependencies
Depends on `timens.h`, `log.h`, proc namespace support, fork/exec availability, and relative executable name `exec` in the current directory.

## Integration Points
Integrated as the `exec` timens test binary; complements `vfork_exec.c` by covering ordinary fork plus exec.

## Risks
The self-exec path assumes the binary name is resolvable as `exec` in the test working directory. Timing tolerance is five seconds, so heavily stalled systems can produce false failures.

## Test/Build Signals
Build through timens Makefile. Runtime has one kselftest plan item and returns pass when child exit status is clean.
