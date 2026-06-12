# Research: sources/linux/tools/testing/selftests/filesystems/dnotify_test.c

## Purpose
Small dnotify exerciser that prints real-time signal notifications for directory modifications.

## Important APIs/Data Structures
`sigaction(SA_SIGINFO)`, `F_SETSIG`, `F_NOTIFY`, `DN_MODIFY`, `DN_CREATE`, `DN_MULTISHOT`, `pause`, and `si_fd`.

## Control Flow
The program installs a signal handler for `SIGRTMIN + 1`, opens the current directory, asks fcntl to deliver dnotify events for modifications and creates, then loops forever pausing and printing the fd reported in the signal info.

## Dependencies
Requires dnotify support and a user/operator or external process to modify the current directory.

## Integration Points
Built as an extended filesystem selftest utility rather than a bounded default test, useful for manual dnotify validation.

## Risks
It never exits on its own and lacks error checking for `open`/`fcntl`; unsuitable for automated pass/fail without a wrapper.

## Test/Build Signals
Runtime signal is printed `Got event on fd=<n>` lines; no kselftest TAP or automatic success condition.
