# Research: sources/linux/include/linux/sync_core.h

## Purpose
This header provides architecture hooks for synchronizing CPU core state before returning to user mode or preparing a core synchronization command.

## Important APIs/Data Structures
The exposed helpers are `sync_core_before_usermode()` and `prepare_sync_core_cmd(struct mm_struct *mm)`. Depending on architecture configuration, they are provided by `asm/sync_core.h` or as empty inline implementations.

## Control Flow
Callers invoke these helpers at architecture-sensitive transition points. On architectures requiring explicit serialization, the architecture implementation performs the needed work. On architectures that already serialize in the relevant path, the inline stubs do nothing.

## Dependencies
The header conditionally depends on `asm/sync_core.h`. It references `struct mm_struct` in the `prepare_sync_core_cmd()` signature.

## Integration Points
It integrates with architecture entry/exit code, memory-management context switching, and features that require instruction/core serialization before userspace execution.

## Risks
Using the dummy implementation on an architecture that needs explicit serialization would be a correctness bug. Conversely, unnecessary heavy synchronization in architecture code could affect syscall/return-to-user performance.

## Test/Build Signals
Build signals include architecture configurations with and without `CONFIG_ARCH_HAS_SYNC_CORE_BEFORE_USERMODE` and `CONFIG_ARCH_HAS_PREPARE_SYNC_CORE_CMD`. Runtime signals are architecture-specific and include correctness of self-modifying code, instruction patching, or memory-management transitions that depend on serialization.
