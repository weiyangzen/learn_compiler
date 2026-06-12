# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_mi_commands.h

## Purpose
This header defines MI command encodings for command-stream control, synchronization, math, batch control, and register/memory operations.

## Important APIs/data structures
- Basic command macros include `MI_NOOP`, `MI_USER_INTERRUPT`, `MI_ARB_CHECK`, `MI_ARB_ON_OFF`, `MI_BATCH_BUFFER_END`, `MI_FORCE_WAKEUP`, and `MI_MATH(n)`.
- Synchronization definitions include `MI_SEMAPHORE_WAIT`, GGTT/poll flags, and compare operation encodings.
- Register and memory operation commands include `MI_STORE_DATA_IMM`, `MI_LOAD_REGISTER_IMM`, `MI_LOAD_REGISTER_REG`, `MI_LOAD_REGISTER_MEM`, `MI_STORE_REGISTER_MEM`, `MI_FLUSH_DW`, `MI_BATCH_BUFFER_START`, and related field masks.
- `MI_OPCODE` and `MI_SUBOPCODE` build command headers using common instruction definitions.

## Control flow
There is no executable logic. Ring and batch emitters construct MI command dwords from these macros; the GPU command streamer interprets them to synchronize, write registers or memory, branch to batches, and flush.

## Dependencies
It includes `instructions/xe_instr_defs.h`.

## Integration points
MI commands are used throughout low-level engine programming, submissions, waits, register programming, batch termination, and synchronization code.

## Risks
MI commands can affect global engine state and memory ordering. Wrong lengths, compare operations, GGTT flags, or address-space bits can cause hangs, missed interrupts, or memory corruption.

## Test/build signals
Build coverage is broad across command emitters. Runtime signals include successful submissions, semaphore waits, user interrupts, register load/store commands, and clean batch termination.
