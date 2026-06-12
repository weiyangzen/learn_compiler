# Research: sources/linux/arch/alpha/Kconfig

## Purpose
Alpha architecture configuration file that selects Alpha-wide capabilities and exposes machine-family, chipset, SMP, memory, and console options.

## Important APIs/Data Structures
- configuration symbols: ALPHA, 64BIT, MMU, ARCH_HAS_ILOG2_U32, ARCH_HAS_ILOG2_U64, GENERIC_CALIBRATE_DELAY, GENERIC_ISA_DMA, PGTABLE_LEVELS, AUDIT_ARCH, ALPHA_GENERIC, ALPHA_ALCOR, ALPHA_DP264, ALPHA_EIGER, ALPHA_LX164, ALPHA_MARVEL, ALPHA_MIATA

## Control Flow
Kconfig processes the file declaratively: sourced fragments are pulled in first, then symbol defaults, dependencies, and `select` relations shape which menu entries and generated configuration symbols become available.

## Dependencies
- system/library features touched directly: nm

## Integration Points
- Its symbols are not useful alone; they influence generated `.config` state only when selected by the kernel Kconfig engine and other sourced fragments.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.
- Memory-mapping and coredump paths are environment-dependent; filesystem policy, coredump configuration, or address-space layout changes can skip or distort the intended scenario.
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the expected menu entries, defaults, and generated config symbols appear during `make *config` workflows.
