# Research: sources/linux/arch/x86/include/asm/numachip/numachip.h

## Purpose
Provides the minimal platform-detection interface for Numascale NumaConnect systems.

## Important APIs/Data Structures
- `numachip_system` indicates whether the running platform is a NumaChip system.
- `pci_numachip_init()` is the early-init PCI discovery hook.

## Control Flow
- There is no inline logic in the header; it simply exposes the platform flag and initialization hook.

## Dependencies
- This is a narrow platform header with no direct include dependencies.

## Integration Points
- Used by x86 platform and topology code that needs to special-case Numascale hardware during discovery.

## Risks
- Because the interface is tiny, the main risk is platform-specific bitrot rather than API complexity.

## Test/Build Signals
- The `__init` marker on `pci_numachip_init()` is the main signal that this header participates in early platform bring-up.
