# Research: sources/linux/arch/riscv/lib/clear_page.S

## Purpose
Provides an optimized `clear_page()` implementation that prefers the Zicboz cache-block-zero instruction when available and falls back to `__memset` otherwise.

## Important APIs/data structures
- `clear_page`: exported page-clear routine.
- `CBOZ_ALT(...)`: alternative patching macro selecting Zicboz-specific sequences.
- Global `riscv_cboz_block_size`: runtime block size used by the zero loop.

## Control flow
- Entry sets `a2 = PAGE_SIZE`.
- If Zicboz is unavailable or block size assumptions do not hold, control jumps to `.Lno_zicboz` and tail-calls `__memset(page, 0, PAGE_SIZE)`.
- Otherwise it repeatedly issues `CBO_ZERO` over the page using alternative-patched loop bodies specialized for several power-of-two block sizes.

## Dependencies
- Alternative instruction patching infrastructure and runtime `riscv_cboz_block_size`.
- Page size constants and `__memset`.

## Integration points
- Used anywhere the kernel needs a page-sized zeroing primitive and the architecture wants an optimized implementation.

## Risks
- Correctness depends on block-size assumptions and alternative patching matching hardware capabilities.
- If hardware reports a block size larger than 4 KiB, the code intentionally abandons the zero-instruction path.

## Test/build signals
- Build signal is gating by `CONFIG_RISCV_ISA_ZICBOZ` from the Makefile.
- Runtime signal is functional page clearing with optional performance improvement on Zicboz-capable systems.
