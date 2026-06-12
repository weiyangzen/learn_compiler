# Research: sources/linux/include/linux/restart_block.h

## Purpose
This header defines the common restart block used when interrupted syscalls need to be restarted with saved state. It supports futex wait, nanosleep, and poll restart data.

## Important APIs/data structures
`enum timespec_type` distinguishes no/native/compat timespec output handling. `struct restart_block` contains `arch_data`, a restart function pointer, and a union of syscall-specific saved state for futex, nanosleep, and poll. It declares `do_no_restart_syscall`.

## Control flow
When a restartable syscall is interrupted, kernel code stores syscall-specific arguments in the current task's restart block and sets `fn`. Later restart handling calls the stored function with the block. `do_no_restart_syscall` is the fallback when restart should not proceed.

## Dependencies
It includes compiler, time64, and types headers and forward-declares user timespec and poll structures. It uses `__user` pointers for saved user buffers.

## Integration points
It integrates syscall implementations, signal interruption handling, compatibility time structures, and architecture restart paths.

## Risks
The union means only the active syscall variant is valid. Incorrect `timespec_type` or user pointer handling can break compat/native restart behavior. Restart functions must validate remaining time and user memory carefully.

## Test/build signals
Signals include syscall interruption tests for futex, nanosleep, and poll; compat syscall coverage; signal delivery/restart behavior; and build coverage for architectures using restart blocks.
