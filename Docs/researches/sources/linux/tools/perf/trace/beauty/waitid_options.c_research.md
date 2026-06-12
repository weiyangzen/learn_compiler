# Research: sources/linux/tools/perf/trace/beauty/waitid_options.c

## Purpose
Formats `waitid` option bitmasks.

## Important APIs/Data Structures
Uses `syscall_arg__scnprintf_waitid_options` and wait option constants such as `WEXITED`, `WSTOPPED`, `WCONTINUED`, `WNOWAIT`, and `WNOHANG`.

## Control Flow
The formatter walks known wait-option bits, appends names, clears bits, and prints unknown residues as hex.

## Dependencies
Depends on system wait constants and perf syscall argument formatting helpers.

## Integration Points
Integrated into perf trace for waitid option arguments.

## Risks
Wait option availability varies across libc/kernel headers, so manual fallback coverage matters if new bits appear.

## Test/Build Signals
Build signal is compilation with system wait headers. Runtime signal is symbolic wait option output.
