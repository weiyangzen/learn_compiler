# Research: sources/linux/arch/parisc/include/asm/ropes.h

## Purpose
Architecture header that defines PARISC SBA/IOC rope and IOMMU host bridge structures for ZX1-class systems.

## Important APIs/Data Structures
Named structures: `struct ioc`, `struct sba_dma_pair`, `struct sba_device`, `struct parisc_device`, `struct resource`, `struct lba_device`, `struct pci_hba_data`. Defined inline/local routines: `IS_ASTRO`, `IS_IKE`, `IS_PLUTO`, `IS_ELROY`, `IS_MERCURY`, `IS_QUICKSILVER`, `agp_mode_mercury`. Important macros/constants: `ZX1_SUPPORT`, `DELAYED_RESOURCE_CNT`, `MAX_IOC`, `ROPES_PER_IOC`, `SBA_SEARCH_SAMPLE`, `ASTRO_RUNWAY_PORT`, `IKE_MERCED_PORT`, `REO_MERCED_PORT`, `REOG_MERCED_PORT`, `PLUTO_MCKINLEY_PORT`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`, `CONFIG_PROC_FS`.

## Dependencies
Direct include dependencies: `asm/parisc-device.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_PROC_FS`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_64BIT`, `CONFIG_PROC_FS` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
