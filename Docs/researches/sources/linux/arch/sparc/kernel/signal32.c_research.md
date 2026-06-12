# Research: sources/linux/arch/sparc/kernel/signal32.c

## Purpose
This file implements the 32-bit compatibility signal ABI used when a sparc64 kernel runs 32-bit user processes. It builds and restores compat signal frames, preserves extra V8PLUS register state, flushes signal trampolines into the I-cache, restarts interrupted syscalls, and supports the legacy compat `sigstack` interface.

## Important APIs/Data Structures
- Frame formats: `struct signal_frame32`, `struct rt_signal_frame32`, `siginfo_extra_v8plus_t`.
- Return paths: `do_sigreturn32()`, `do_rt_sigreturn32()`.
- Frame builders: `setup_frame32()`, `setup_rt_frame32()`, `get_sigframe()`, `flush_signal_insns()`.
- Signal dispatch: `handle_signal32()`, `syscall_restart32()`, `do_signal32()`.
- Compat stack syscall: `do_sys32_sigstack()`.

## Control Flow
Both sigreturn paths start by synchronizing user windows, validating the compat frame pointer, checking saved PC/NPC alignment, and restoring integer registers, selected `%tstate` bits, FPU state, register-window save areas, signal masks, and alt-stack state. When V8PLUS PSR bits indicate an expanded register layout, the code also restores the saved upper halves of globals/outs and `%asi`. Frame creation computes the required frame size, optionally appends FPU and saved-window blobs, writes a compat-visible register snapshot plus the extra V8PLUS metadata, copies or synthesizes the saved register window, and installs either a user-supplied restorer or a two-instruction trampoline. Because the flush instruction only works in the primary ASI, `flush_signal_insns()` manually walks current page tables to flush the physical backing of the compat trampoline. `do_signal32()` restarts interrupted syscalls when needed and hands off to the compat frame builders.

## Dependencies
- Generic signal delivery helpers and compat signal-set/alt-stack utilities.
- `sigutil.h` helpers for FPU and register-window save/restore.
- SPARC64 page-table walking and cache-flush primitives.
- `psrcompat.h` conversions between `%tstate` and 32-bit PSR views.

## Integration Points
`signal_64.c` delegates to `do_signal32()` when `TIF_32BIT` is set. `process_64.c` and `rtrap_64.S` provide the register-window and trap-state model this compat layer serializes. Ptrace compat support in `ptrace_64.c` uses the same PSR/tstate translation conventions.

## Risks
This is a compatibility layer with multiple fragile translations: 64-bit kernel state to 32-bit signal frames, V8PLUS upper-register preservation, compat signal masks, and kernel-assisted trampoline I-cache flushing. Any mismatch breaks 32-bit userspace in subtle ways. The manual page-table walk in `flush_signal_insns()` is especially sensitive to MMU changes.

## Test/Build Signals
Compile-time assertions on `siginfo_t` layout are explicit build signals that the compat marshalling matches the ABI. Runtime signals are correct signal delivery and return for 32-bit tasks on sparc64, preserved V8PLUS state across handlers, and functioning compat `sigstack` behavior.
