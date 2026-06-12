# Research: sources/linux/arch/powerpc/platforms/44x/pci.h

## Purpose
Large register-definition header for PPC4xx PCI/PCI-X/PCIe host bridge support. It centralizes offsets, masks, and SoC-specific SDR/DCR register names used throughout `pci.c`.

## Important APIs/Data Structures
- PCI-X host register offsets (`PCIX0_*`, `PCIL0_*`).
- PCIe DCR/SDR register offsets (`DCRO_PEGPL_*`, `PESDR*_*`, `PEUTL_*`, `PECFG_*`).
- Control-bit helpers such as `GPL_DMER_MASK_DISA`, `PESDRx_RCSSET_*`, `PECFG_TLDLP_*`, and 460SX/476FPE outbound-window flags.

## Control Flow
- No runtime behavior.
- Supplies symbolic constants for all outbound/inbound window programming, reset/link checks, PHY setup, and config-space layout in `pci.c`.

## Dependencies
- Consumed by the 44x PCI subsystem.
- Assumes exact hardware register layouts for multiple PPC4xx SoC families.

## Integration Points
- This header is the contract layer that allows a single `pci.c` to support several distinct bridge implementations.

## Risks
- Any wrong offset or bit mask silently corrupts low-level bridge programming.
- The header mixes multiple SoC families, so name collisions or misuse across families are easy maintenance hazards.

## Test/Build Signals
- Build signal is successful inclusion by `pci.c`.
- Runtime signal is coherent bridge initialization and link/dma behavior matching the selected SoC family.
