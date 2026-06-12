# Research: sources/linux/arch/loongarch/net/bpf_jit.h

## Purpose
This header defines the LoongArch BPF JIT context structures, code-emission helpers, instruction-length accounting, and helper prototypes shared by the architecture JIT implementation.

## Important APIs/data structures
- `struct jit_ctx`: compilation state, including `prog`, `idx`, offsets, extable count, RW/RX image pointers, stack size, and arena/user VM bases.
- `struct jit_data`: stores packed binary headers plus a saved `jit_ctx` for extra-pass subprogram JITing.
- `emit_nop()` and the `emit_insn()` macro.
- Immediate-range predicates like `is_signed_imm12()` and `is_unsigned_imm12()`.
- Offset helpers `bpf2la_offset()` and `epilogue_offset()`.
- Width-extension helpers `emit_zext_32()`, `emit_sext_32()`, `emit_abi_ext()`.
- Register and move helpers `move_addr()`, `move_imm()`, `move_reg()`.
- Branch helper declarations such as `emit_cond_jmp()` and `emit_uncond_jmp()` are used from the implementation.

## Control flow
- The header mostly provides inline helpers:
  - `emit_insn()` writes an encoded instruction when `ctx->image` is present and always increments `ctx->idx`.
  - Offset helpers translate BPF-relative jump offsets into LoongArch instruction offsets.
  - Immediate and extension helpers decide how values must be loaded or width-adjusted to satisfy the ABI.
- These helpers are used in both dry sizing passes and final code-generation passes.

## Dependencies
- Generic BPF and exception types.
- LoongArch instruction encoders and immediate-range helpers from `asm/inst.h`.
- Kernel memory allocation and binary-pack declarations used by the JIT implementation.

## Integration points
- Included by `bpf_jit.c` as the local architecture support header.
- Encapsulates the assumptions that keep dry-run sizing and final code emission consistent.

## Risks
- Header inlines are part of the code generator’s semantics; changing them affects every instruction-emission path.
- Any mismatch between helper assumptions and the real LoongArch encoding rules would break generated code globally.

## Test/build signals
- Build signal: successful compilation of `bpf_jit.c` against these inline helpers and structure definitions.
- Runtime signal: stable instruction counts between sizing and final emission imply the header helpers are consistent.
