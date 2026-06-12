# Research: sources/linux/drivers/iommu/fsl_pamu.h

## Purpose
This header defines the Freescale PAMU hardware register layout, PAACE/OME descriptor layout, bitfield helpers, constants, and cross-file function prototypes used by the low-level PAMU driver and the IOMMU domain integration.

## Important APIs/Data Structures
The main data structures are `struct pamu_mmap_regs`, `struct paace`, and `struct ome`. `struct paace` models primary and secondary PAACE entries, including address bitfields, domain attributes, implementation attributes, translated window base fields, secondary table index, and operation encoding. The header also defines `set_bf()` and `get_bf()` plus masks for PAACE validity, permissions, address/window size, address translation mode, operation translation mode, stash/cache ID, and PAMU interrupt/status registers.

## Control Flow
This file has no executable control flow. It enables control flow in `fsl_pamu.c` and `fsl_pamu_domain.c` by defining the packed descriptor fields those files mutate before calling memory barriers and enabling LIODNs.

## Dependencies
It includes Linux IOMMU and PCI headers and the architecture stash hint definitions from `asm/fsl_pamu_stash.h`. The constants assume PAMU CCSR register offsets, PAACE entry size/encoding, and operation mapping encodings used by Freescale CoreNet SoCs.

## Integration Points
The declared functions are the private ABI between PAMU hardware setup and domain management: LIODN enable/disable, PPAACE configuration, stash lookup/update, OME index selection, and domain initialization. `PAACT_SIZE`, `SPAACT_SIZE`, and `OMT_SIZE` drive table allocation in the probe path.

## Risks
The bitfield macros require every mask to have a matching `_SHIFT` constant. Table entry counts are hard coded to accommodate U-Boot LIODN values and may not reflect future hardware. Incorrect descriptor definitions can silently program invalid DMA permissions or operation mappings.

## Test/Build Signals
Build success validates that architecture stash headers and Linux IOMMU types are available. Runtime validation comes indirectly from PAMU probe success, valid LIODN configuration, and absence of PAMU access-violation interrupts.
