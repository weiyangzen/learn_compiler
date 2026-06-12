# Research: sources/linux/arch/mips/mm/physaddr.c

## Purpose
Implements checked virtual-to-physical translation helpers for MIPS kernel addresses. It adds debugging validation around raw address conversion and symbol-address translation.

## Important APIs/data structures
- `__debug_virt_addr_valid(unsigned long x)` screens linear kernel addresses and special-cases `MAX_DMA_ADDRESS`.
- `__virt_to_phys(const void *x)` warns on invalid non-linear addresses before delegating to `__virt_to_phys_nodebug()`.
- `__phys_addr_symbol(unsigned long x)` bounds-checks kernel symbol addresses against `_text` and `_end` before calling `__pa_symbol_nodebug()`.

## Control flow
The file validates call sites instead of performing complex translation itself. `__virt_to_phys()` issues a warning if the input falls outside the expected linear mapping conditions, while `__phys_addr_symbol()` triggers `VIRTUAL_BUG_ON` if a caller passes a non-kernel-symbol address.

## Dependencies
Uses Linux bug/debug infrastructure plus MIPS address-space helpers from `asm/addrspace.h`, `asm/io.h`, `asm/page.h`, and `asm/dma.h`. Configuration flags such as `CONFIG_EVA` and `CONFIG_HIGHMEM` alter validity checks.

## Integration points
Exports the low-level translation routines used by DMA, low-level MM, and platform code that needs physical addresses for kernel linear mappings or linked kernel symbols.

## Risks
The functions intentionally allow historically questionable inputs like `MAX_DMA_ADDRESS`, so they balance debug strictness against compatibility. Misuse outside the linear map can silently become architecture-specific breakage if warnings are ignored.

## Test/build signals
Both helpers are exported, suggesting broad runtime use. The main signal is warning/assert behavior under debug kernels rather than dedicated tests.
