# Research: sources/linux/arch/riscv/lib/riscv_v_helpers.c

## Purpose
Provides the C wrapper that decides whether vectorized usercopy can run and falls back to scalar usercopy when vector use is unavailable or incomplete.

## Important APIs/data structures
- `enter_vector_usercopy(void *dst, void *src, size_t n, bool enable_sum)`.
- External assembly entry points `__asm_vector_usercopy*` and scalar fallbacks.
- Global `riscv_v_usercopy_threshold`.

## Control flow
- The wrapper first checks `may_use_simd()`.
- If vector use is allowed, it brackets the copy in `kernel_vector_begin()/end()`, calls the appropriate assembly routine, and if the routine reports a remainder, advances pointers and falls back to scalar copying for the tail/fault-recovery portion.
- If vector use is unavailable, it goes directly to the scalar fallback.

## Dependencies
- RISC-V SIMD/vector state management and optional MMU support.
- Assembly usercopy routines in `uaccess_vector.S` and scalar routines in `uaccess.S`.

## Integration points
- Reached from `__asm_copy_to_user` / `__asm_copy_from_user` when vector ISA support is built and the size exceeds the threshold.

## Risks
- The `enable_sum` boolean and the function names suggest inverted naming semantics; the call sites must stay consistent with the assembly routines’ expectation about whether `SR_SUM` is already enabled.
- Vector entry must be avoided in contexts where SIMD use is forbidden.

## Test/build signals
- Build gating is `CONFIG_RISCV_ISA_V` and `CONFIG_MMU`.
- Runtime signal is successful large usercopy acceleration without corrupting vector state or fault handling.
