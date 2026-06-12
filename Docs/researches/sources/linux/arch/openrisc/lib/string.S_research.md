# Research: sources/linux/arch/openrisc/lib/string.S

## Purpose
Assembly implementations of low-level user-copy helpers used by `uaccess.h` for copy and clear operations.

## Important APIs/Data Structures
- assembly labels: `__copy_tofrom_user`, `__clear_user`

## Control Flow
The assembly entry points iterate over user buffers while handling faults through exception-table aware helpers, returning partial counts when a copy or clear cannot complete.

## Dependencies
- Direct includes: `linux/linkage.h`, `asm/errno.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Provides low-level primitives that generic kernel code or modules call through exported symbols or architecture overrides.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
The main build signal is successful assembly plus boot/runtime exercise of the relevant path, since most defects surface only when the generated image executes on hardware or emulation.
