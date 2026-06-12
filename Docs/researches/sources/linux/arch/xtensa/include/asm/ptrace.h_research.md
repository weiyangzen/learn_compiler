# Research: sources/linux/arch/xtensa/include/asm/ptrace.h

## Purpose
- Defines the kernel-side saved-register frame format used on Xtensa exception, interrupt, and syscall entry.

## Important APIs/Data Structures
- `struct pt_regs` with core special registers, optional user register blocks, and the full `areg[]` register file image.
- Helpers such as `task_pt_regs()`, `user_mode()`, `instruction_pointer()`, `return_pointer()`, `user_stack_pointer()`, and `regs_return_value()`.
- Trace hooks `do_syscall_trace_enter()` and `do_syscall_trace_leave()`.

## Control Flow
- Entry assembly populates this frame on the kernel stack and later uses its fields to decide user versus kernel return, syscall number, and window restoration.
- Profiling support uses `profile_pc()` with SMP-specific lock-function fallback semantics.

## Dependencies
- Depends on the UAPI ptrace register IDs plus Xtensa coprocessor and core definitions.
- Assembly consumers rely on `asm-offsets.h` constants derived from this layout.

## Integration Points
- Central contract between `entry.S`, `ptrace.c`, signal handling, perf callchains, hw-breakpoint handling, and syscall tracing.

## Risks
- Changing this structure or its helper semantics without updating assembly offsets would corrupt exception save/restore and ptrace-visible state.
- The distinction between `pc`, `depc`, and rotated return addresses is architecture-specific and easy to misuse.

## Test/Build Signals
- Build signal is successful offset generation in `asm-offsets.c` and clean compilation of ptrace or signal code.
- Runtime signals are correct register dumps, syscall argument decoding, and stable exception return paths.
