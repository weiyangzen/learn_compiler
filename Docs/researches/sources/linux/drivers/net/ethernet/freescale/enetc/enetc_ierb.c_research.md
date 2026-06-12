# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_ierb.c

## Purpose
This file implements a platform driver for the LS1028A ENETC Integrated Endpoint Register Block. It adjusts pre-boot IERB settings so ENETC PFs have FIFO/buffer parameters suitable for jumbo frames and intelligent dropping before PFs rely on read-only transferred values after FLR.

## Important APIs and Data Structures
- `struct enetc_ierb` stores the mapped IERB register base.
- `enetc_ierb_register_pf()` is exported so PF probe can register a PCI PF with the IERB platform device and program per-port FIFO credits.
- `enetc_ierb_probe()` maps the IERB resource and writes the global free-buffer depletion threshold.
- Register macros describe per-port TX/RX buffer credit/allocation registers and `ENETC_IERB_FMBDTR`.

## Control Flow
Probe allocates driver state, maps the first platform resource, writes the free buffer depletion threshold, then stores drvdata. PF registration converts PCI function to a port number, defers if IERB drvdata is not available, calculates TX credit, TX allocation, and RX credit from `ENETC_MAC_MAXFRM_SIZE`, and writes the per-port IERB registers.

## Dependencies
- Uses platform-device, OF, PCI, and MMIO APIs.
- Calls `enetc_pf_to_port()` and uses `ENETC_MAC_MAXFRM_SIZE` from ENETC headers.
- The legacy PF driver finds this platform device by compatible string and calls `enetc_ierb_register_pf()`.

## Integration Points
- Matched by compatible `fsl,ls1028a-enetc-ierb`.
- `enetc_pf_register_with_ierb()` in the legacy PF driver locates the IERB platform device and calls the exported registration function.
- Values written here affect later PF port behavior after FLR.

## Risks
- If the IERB node is missing or disabled, PF probe only warns and continues, possibly with insufficient FIFO settings.
- Per-port configuration depends on `enetc_pf_to_port()` recognizing the PCI function.
- The driver assumes defaults have no strict reservations and does not partition FIFO across unused ports.
- Incorrect jumbo-frame credit calculations could cause data-path drops or internal memory pressure.

## Test and Build Signals
- Build should verify the exported symbol is available to the PF module.
- Runtime validation should cover IERB probe, PF registration before/after platform drvdata is available, missing IERB DT node, and jumbo-frame traffic under RX/TX pressure.
- Useful signals include absence of PF warning about IERB registration, successful register writes, and no FIFO-related lockups or drops under stress.
