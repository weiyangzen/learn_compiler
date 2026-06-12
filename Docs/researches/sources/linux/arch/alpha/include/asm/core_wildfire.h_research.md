# Research: sources/linux/arch/alpha/include/asm/core_wildfire.h

## Purpose
This header captures the Wildfire system topology and linear I/O mapping scheme for very large Alpha systems with multiple QBBs, PCAs, and high IRQ fan-out.

## Important APIs/data structures
- Topology constants and masks: `WILDFIRE_MAX_QBB`, `WILDFIRE_PCA_PER_QBB`, `WILDFIRE_IRQ_PER_PCA`, `WILDFIRE_NR_IRQS`, entity masks, existence macros, and exported topology bitmaps/masks.
- Large CSR structure families: `wildfire_qsd`, `wildfire_fast_qsd`, `wildfire_qsa`, `wildfire_iop`, `wildfire_gp`, `wildfire_pca`, `wildfire_ne`, `wildfire_fe`, `wildfire_pci`.
- Address-calculation macros for QBB, hose, and entity mapping, including `WILDFIRE_pci(q,h)` and related helpers.
- Mapping/query helpers: `wildfire_ioportmap`, `wildfire_ioremap`, `wildfire_is_ioaddr`, `wildfire_is_mmio`.
- `io_trivial.h` instantiation for fully linear access.

## Control flow
The header is largely declarative. The runtime helpers simply bias addresses into Wildfire’s IO or memory windows and classify MMIO based on a high address bit, leaving actual reads/writes to the trivial generated helpers.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, and `asm/io_trivial.h`.
- External topology state variables populated by Wildfire platform code.

## Integration points
- Included by `asm/io.h` under `CONFIG_ALPHA_WILDFIRE`.
- Provides the namespace and structures used by Wildfire interrupt, topology-discovery, and PCI code.
- The very large IRQ count feeds directly into Alpha IRQ sizing logic.

## Risks
- Topology encoding is complex; incorrect QBB/PCA/hose mapping would misroute I/O or interrupts.
- Several structures are marked “not complete,” signaling partial modeling.
- The system scales to thousands of IRQs, increasing pressure on any code assuming small interrupt spaces.

## Test/build signals
- Build signal is successful Wildfire-platform compilation with the exported topology globals.
- Runtime signals include correct QBB discovery, PCI hose access, and interrupt routing.
