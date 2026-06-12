# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic_hdr.h

## Purpose
- Defines low-level NetXen hardware register, CRB window, PCI memory, interrupt, NIU, flash, link, temperature, semaphore, device-state, and legacy interrupt mapping constants.
- Serves as the hardware address map used by NetXen source files through higher-level helpers in `netxen_nic.h` and hardware access code.

## Important APIs/Data Structures
- `netxen_crbword_t` names a little-endian CRB word.
- Hub and agent enums define CRB agent identifiers and PCI/X CRB map indexes.
- `NETXEN_HW_CRB_HUB_AGT_ADR_*` macros compose hub/agent CRB addresses for hardware blocks.
- CRB window macros define major address spaces such as `NETXEN_CRB_NIU`, `NETXEN_CRB_ROMUSB`, `NETXEN_CRB_PCIX_HOST`, `NETXEN_CRB_PEG_NET_*`, DDR/QDR, CAM, and PCI memory ranges.
- NIU register macros cover GB, XG, XG1, and P3 802.3ap MAC, MII, pause, frame-count, and link-status registers.
- Firmware/control macros define CDRP offsets, firmware capability registers, device-state registers, temperature helpers, PCI semaphore locks, WOL, DIMM, and firmware error decoding.
- `struct netxen_legacy_intr_set` and `NX_LEGACY_INTR_CONFIG` map PCI functions to interrupt vector, status, mask, and trigger registers.

## Control Flow
- There is no executable control flow; source files use these macros to compute register addresses passed to `NXRD32()`, `NXWR32()`, `netxen_get_ioaddr()`, or related IO helpers.
- Address computation follows a layered model: hub/agent ids produce CRB windows, windows produce block bases, and block bases plus offsets produce concrete register addresses.
- Revision and port macros guide runtime code in choosing P2/P3, GB/XG, function-specific, or port-specific register locations.

## Dependencies
- Includes only kernel/types headers and depends on standard fixed-width integer types.
- Integrated by `netxen_nic.h`, which adds driver structures and IO helper macros.
- Constants are consumed by context, ethtool, hardware access, initialization, and main driver code.

## Integration Points
- `netxen_nic_ctx.c` uses CDRP offsets, context CRB addresses, firmware states, and register mapping values.
- `netxen_nic_ethtool.c` uses firmware version, link state, pause, register dump, WOL, coalescing, and dump-control constants.
- Hardware access code uses PCI/CRB window and semaphore definitions to safely access device memory/register spaces.

## Risks
- Register constants are hardware ABI; a bad value can read or write the wrong hardware block.
- Many macros share similar names and offsets across functions/ports, making copy/paste errors difficult to spot.
- Some device-state names preserve historical misspellings, so renaming would break consumers even if spelling improves.
- Direct address arithmetic assumes the hardware memory map and BAR windowing model used by the rest of the driver.

## Test/Build Signals
- Build signal is successful macro expansion across all NetXen objects.
- Runtime signals include valid firmware version reads, working interrupt masking, correct link-state reporting, successful firmware commands, and no PCI/CRB window access faults.
- Hardware validation should cover multiple PCI functions, legacy INTx and MSI/MSI-X paths, P2 and P3 revisions, GB and XG port modes, and WOL/device-state register use.
