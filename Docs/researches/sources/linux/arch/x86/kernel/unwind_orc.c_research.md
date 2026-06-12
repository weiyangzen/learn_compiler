# Research: sources/linux/arch/x86/kernel/unwind_orc.c

## Purpose
This file implements the ORC-based x86 unwinder, using build-generated unwind tables to reconstruct previous stack state without depending on frame pointers.

## Important APIs/data structures
- ORC table anchors: `__start_orc_unwind_ip`, `__stop_orc_unwind_ip`, `__start_orc_unwind`, `__stop_orc_unwind`, plus `ORC_HEADER`.
- `orc_lookup[]` fast-lookup infrastructure and `lookup_num_blocks`.
- `orc_find()`, `__orc_find()`, `orc_module_find()`, `orc_ftrace_find()`, `orc_bpf_find()`: metadata lookup paths for vmlinux, modules, ftrace trampolines, and BPF JIT code.
- Fallback ORC entries: `orc_fp_entry` for frame-pointer-like generated code and `null_orc_entry` for `IP==0`.
- Public unwinder interface: `unwind_init()`, `unwind_get_return_address()`, `unwind_get_return_address_ptr()`, `unwind_next_frame()`, `__unwind_start()`.

## Control flow
- `unwind_init()` validates the build-generated ORC tables, seeds the block lookup array, and sets `orc_init` so runtime unwinding is allowed.
- At runtime, `__unwind_start()` initializes state from regs, current CPU register snapshot, or a sleeping task’s `inactive_task_frame`, then locates the starting stack segment.
- `unwind_next_frame()` finds the `orc_entry` for `state->ip` or `state->ip - 1` depending on whether the current frame is a signal frame. It decodes how to compute the previous stack pointer from `orc->sp_reg` and offsets, optionally dereferencing stack memory when the rule is indirect.
- It then decodes frame type: normal call frame, full regs frame, or partial iret regs frame, updating `state->ip`, `state->sp`, `state->regs`, `state->prev_regs`, `state->full_regs`, and `state->signal`.
- Finally it reconstructs BP according to `orc->bp_reg`, verifies stack direction, and either returns success or marks the unwind as erroneous and terminated.
- Module ORC tables are sorted at load time by `unwind_module_init()` using a custom swap routine that keeps IP and unwind entries aligned.

## Dependencies
- Objtool-generated ORC metadata and lookup headers, module infrastructure, kernel sorting, BPF JIT helpers, and generic stack/unwind helpers.
- `ftrace_ops_trampoline()`, `bpf_has_frame_pointer()`, and module `arch.orc_*` fields are key integration dependencies.

## Integration points
- `vmlinux.lds.S` emits `ORC_UNWIND_TABLE`, making linker layout part of this backend’s contract.
- Dynamic modules call `unwind_module_init()` so their ORC tables can participate in global unwinding.
- Ftrace and BPF support are explicitly integrated, which broadens coverage beyond statically linked C code.
- The backend exports the common unwinder entry points consumed by stacktrace and diagnostic subsystems.

## Risks
- The code is only as correct as the generated ORC metadata; table corruption or missing coverage disables the unwinder or forces unreliable frame-pointer fallback.
- The logic is subtle around signal frames, rethook-modified return addresses, and temporary register-held stack pointers; mistakes here can silently corrupt traces.
- The file refuses to unwind tasks currently executing on another CPU, acknowledging concurrency hazards in remote stack inspection.

## Test/build signals
- `early_param("unwind_debug", ...)` enables extra dump output for diagnosing unwind failures.
- `unwind_init()` emits explicit warnings for missing, malformed, or corrupt ORC sections.
- Successful integration is also signaled indirectly by linker-emitted ORC sections and module ORC sorting at load time.
