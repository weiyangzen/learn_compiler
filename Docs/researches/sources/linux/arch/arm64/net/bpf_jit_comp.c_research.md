# Research: sources/linux/arch/arm64/net/bpf_jit_comp.c

## Purpose
This C implementation supplies architecture-specific runtime behavior inside the kernel for the assigned component. Its substantive routines include emit, emit_u32_data, emit_a64_mov_i, i64_i16_blocks, emit_a64_mov_i64, emit_bti. The leading comments indicate: BPF JIT compiler for ARM64 Copyright (C) 2014-2016 Zi Shen Lim <zlim.lnx@gmail.com>.

## Important APIs/Data Structures
Callable routines: emit, emit_u32_data, emit_a64_mov_i, i64_i16_blocks, emit_a64_mov_i64, emit_bti, emit_kcfi, emit_addr_mov_i64. Structures or typed state: jit_ctx, bpf_prog, bpf_plt, bpf_insn, bpf_prog_aux, bpf_array, exception_table_entry, pt_regs. Notable macros/constants: pr_fmt, TMP_REG_1, TMP_REG_2, TCCNT_PTR, TMP_REG_3, PRIVATE_SP, ARENA_VM_START, check_imm. Direct header dependencies start with: linux/arm-smccc.h, linux/bitfield.h, linux/bpf.h, linux/cfi.h, linux/filter.h, linux/memory.h.

## Control Flow
Control flow is implemented in C helpers and exported routines, typically starting from architecture entry points or mm/runtime hooks and branching on CPU state, fault outcome, ABI mode, or configuration. A `switch`-style dispatch is present and selects behavior by decoded opcode, mode, or event type. Looping code iterates over register fields, bytes, pages, or capability tables rather than relying on generic helpers alone.

## Dependencies
The file directly includes linux/arm-smccc.h, linux/bitfield.h, linux/bpf.h, linux/cfi.h, linux/filter.h, linux/memory.h, linux/printk.h, linux/slab.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Runtime behavior is coupled to the architecture headers, low-level exception/trace infrastructure, and subsystem entry points referenced in the file.

## Integration Points
Integration occurs through the file's callable entry points (emit, emit_u32_data, emit_a64_mov_i, i64_i16_blocks, emit_a64_mov_i64, emit_bti) and through hooks/macros referenced by surrounding arch code.

## Risks
Architecture-specific runtime code often handles privileged state, faults, or memory ordering, so small logic errors can become hard-to-debug crashes or data corruption. User-memory or privilege-boundary handling is visible here, which raises the risk of security-sensitive access-control regressions.

## Test/Build Signals
Validation requires successful compilation plus runtime exercise of the architecture hook implemented in this translation unit. Runtime-oriented smoke points include: emit, emit_u32_data, emit_a64_mov_i, i64_i16_blocks, emit_a64_mov_i64, emit_bti.
