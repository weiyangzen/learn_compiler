# Research: sources/linux/include/linux/highuid.h

## Purpose
This header supports compatibility between full-width kernel UID/GID values and legacy 16-bit UID/GID interfaces or filesystems.

## Important APIs/Data Structures
It declares overflow UID/GID globals, default overflow constants, conversion macros `high2lowuid`, `low2highuid`, `SET_UID`, `SET_GID`, filesystem overflow globals, `fs_high2lowuid`, `fs_high2lowgid`, and 16-bit extraction helpers.

## Control Flow
When `CONFIG_UID16` is enabled, conversions map values outside 16 bits to configured overflow IDs for legacy syscalls while preserving `-1` sentinel semantics on input. Filesystem conversion macros always provide 16-bit on-disk fallback behavior.

## Dependencies
It includes `linux/types.h` for UID/GID typedefs and uses configuration-dependent typedefs provided by architecture/uapi headers.

## Integration Points
Legacy syscall implementations and filesystems with 16-bit owner fields use these macros to avoid truncating high IDs to privileged or unintended values.

## Risks
Incorrect conversion can expose wrong ownership or map high IDs to low values. Overflow globals are policy-sensitive and must be initialized consistently with sysctl/default behavior.

## Test/Build Signals
Build with and without `CONFIG_UID16`. Tests should cover chown/stat legacy paths, `-1` sentinel handling, high UID/GID files on 16-bit filesystems, and overflow ID sysctl behavior.
