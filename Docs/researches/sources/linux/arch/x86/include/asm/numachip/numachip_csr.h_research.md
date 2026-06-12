# Research: sources/linux/arch/x86/include/asm/numachip/numachip_csr.h

## Purpose
Defines CSR address calculations and MMIO access helpers for Numascale NumaChip local and global control/status registers.

## Important APIs/Data Structures
- `CSR_NODE_*`, `CSR_OFFSET_MASK`, `CSR_G0_NODE_IDS`, and `CSR_G3_EXT_IRQ_GEN` describe the CSR addressing scheme.
- `lcsr_address()`, `read_lcsr()`, and `write_lcsr()` provide the original NumaChip local CSR accessors.
- `numachip2_lcsr_address()`, `numachip2_read32_lcsr()`, `numachip2_read64_lcsr()`, `numachip2_write32_lcsr()`, `numachip2_write64_lcsr()`, and `numachip2_timer()` cover the second-generation layout.

## Control Flow
- The first-generation helpers compute a virtual address by combining the direct-mapped local CSR base, a fixed local node ID, and the masked CSR offset, then byte-swap on 32-bit reads/writes.
- The NumaChip2 helpers use a fixed window below 4G and do not apply byte-swapping, reflecting a different hardware interface.

## Dependencies
- Depends on `linux/smp.h` and `linux/io.h` for CPU ID and MMIO accessors.
- Also relies on the x86 `__va()` direct-map convention even though it is not included locally here.

## Integration Points
- Used by NumaChip platform code to program timers, APIC delivery, and CSR-controlled topology/interrupt features.

## Risks
- These helpers assume fixed hardware windows and direct-map availability. Using them outside the expected early/platform context would be unsafe.
- The first-generation byte-swap requirement is easy to get wrong and would silently corrupt CSR programming.

## Test/Build Signals
- The comments about PMD-size alignment and the second-generation fixed 16MB window are strong platform-build signals.
- Runtime validation comes from successful NumaChip platform initialization and timer/interrupt behavior.
