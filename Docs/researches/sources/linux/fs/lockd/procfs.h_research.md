# Research: sources/linux/fs/lockd/procfs.h

## Purpose
`procfs.h` declares lockd procfs setup and teardown helpers and supplies no-op stubs when procfs is disabled.

## Important APIs/Data Structures
The key APIs are `lockd_create_procfs()` and `lockd_remove_procfs()`. Under `CONFIG_PROC_FS`, they are external functions implemented in `procfs.c`; otherwise, static inline stubs return success and do nothing.

## Control Flow
There is no independent runtime flow. Build-time conditionals select whether lockd init/exit performs real procfs operations or no-op calls.

## Dependencies
The header depends on `CONFIG_PROC_FS` and the lockd initialization code that calls these helpers.

## Integration Points
Lockd service/module init can call these helpers unconditionally because the header hides procfs configuration differences. The Makefile compiles `procfs.o` only when procfs is enabled.

## Risks
Stub behavior means callers will not know procfs is disabled unless they check configuration elsewhere. The real implementation must match these prototypes. Init code should still handle negative returns when procfs is enabled.

## Test/Build Signals
Signals include successful builds with `CONFIG_PROC_FS=y` and `CONFIG_PROC_FS=n`, plus runtime proc entry creation only in the enabled configuration.
