# Research: sources/linux/arch/riscv/kernel/copy-unaligned.S

## Purpose
Implements low-level helpers for copying unaligned memory on RISC-V using either register-width loads/stores or byte operations.

## Important APIs/Data Structures
- `__riscv_copy_words_unaligned(void *dst, const void *src, size_t size)`.
- `__riscv_copy_bytes_unaligned(void *dst, const void *src, size_t size)`.
- Uses `SYM_TYPED_FUNC_START`, `REG_L`, and `REG_S` assembly helpers.

## Control Flow
Each helper rounds the requested size down to an 8-element chunk boundary, computes the end pointer, and loops loading eight units from source and storing them to destination. The word variant copies eight `SZREG` units per iteration; the byte variant copies eight single-byte values.

## Dependencies
Depends on the architecture assembly macro layer and the matching prototypes in `copy-unaligned.h`.

## Integration Points
Acts as a backend for code paths that need explicit unaligned-copy behavior, likely alongside scalar/vector misaligned-access probing and mitigation logic elsewhere in the architecture code.

## Risks
- Both helpers intentionally truncate the copy length rather than handling the tail, so callers must manage any remainder.
- Word-copy correctness assumes the target environment permits the chosen unaligned access behavior for this helper’s use case.

## Test/Build Signals
- The typed symbol wrappers indicate the functions participate in CFI-aware kernel assembly conventions.
- Runtime validation should include odd addresses and non-multiple tail sizes handled by caller code.
