# Research: sources/linux/arch/riscv/lib/uaccess.S

## Purpose
Implements scalar user memory copy/clear assembly helpers with exception-table fixups and optional vector-dispatch frontends.

## Important APIs/data structures
- Frontends `__asm_copy_to_user`, `__asm_copy_from_user`, and SUM-enabled variants.
- Scalar backends `fallback_scalar_usercopy` and `fallback_scalar_usercopy_sum_enabled`.
- `__clear_user`.
- `fixup` macro plus `_asm_extable` annotations to recover from faults.

## Control flow
- Vector-capable frontends may tail-call `enter_vector_usercopy` when size exceeds `riscv_v_usercopy_threshold`.
- Scalar copy enables `SR_SUM` when required, then aligns the destination, chooses between aligned word-copy and misaligned shift-copy, and byte-copies the tail.
- Any load/store fault jumps to fixup code that returns the number of bytes not copied.
- `__clear_user` zero-fills a user range with aligned word stores and byte edge handling, similarly returning uncleared byte count on fault.

## Dependencies
- CSR `STATUS.SUM`, exception table infrastructure, vector threshold global, and optional vector helper wrapper.

## Integration points
- Core architecture backend for `copy_to_user`, `copy_from_user`, and `clear_user`.
- Works with `mm/extable.c` fixup handlers and the vector usercopy wrapper/helper assembly.

## Risks
- Fault-recovery byte-count semantics are ABI-visible to higher-level uaccess code.
- SUM enable/disable ordering is privileged-state sensitive.
- Misaligned shift-copy path is subtle and must preserve exact byte order.

## Test/build signals
- MMU and vector configuration affect which frontends can dispatch to vector helpers.
- Runtime signals include correct short copy return values, fault recovery, and large-copy correctness.
