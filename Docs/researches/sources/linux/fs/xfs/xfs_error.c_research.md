# Research: sources/linux/fs/xfs/xfs_error.c

## Purpose
Implements XFS error injection sysfs controls for debug builds and common metadata corruption/verifier reporting helpers.

## Important APIs/Data Structures
Debug builds define default errortag random factors and names from `xfs_errortag.h`, `struct xfs_errortag_attr`, sysfs ops, and an errortag kobject type. Public debug APIs include init/delete, test, delay, add by number/name, copy, and clearall. Always-built reporting APIs include `xfs_error_report`, `xfs_corruption_error`, `xfs_buf_corruption_error`, `xfs_buf_verifier_error`, `xfs_verifier_error`, and `xfs_inode_verifier_error`.

## Control Flow
Errortag sysfs store accepts `default` or an integer and updates the mount's errortag array; show prints the current value. Tests randomly inject based on the configured factor and log the callsite; delay injects millisecond stalls. Reporting helpers gate stack traces and hex dumps by `xfs_error_level`, tag alerts with panic tags where applicable, set buffer I/O errors for verifier failures, and tell operators to run repair.

## Dependencies
Depends on XFS sysfs wrappers, mount state, errortag definitions, random number helpers, ratelimited warnings, buffer/inode structures, hex dump and stack trace helpers.

## Integration Points
Used throughout XFS verifiers, corruption checks, fault-injection sites, and shutdown paths. The header macros capture file, line, and return address for diagnostics.

## Risks
Debug errortags can deliberately create failures and delays, so production builds stub them out. Error reporting must avoid excessive dumps unless configured, but still preserve enough context to diagnose corruption.

## Test/Build Signals
Debug build signals include `/sys/fs/xfs/.../errortag` attributes and error injection logs. Runtime signals include verifier alerts, first-128-byte dumps at low error level, stack traces at high level, and panic behavior controlled by panic tags.
