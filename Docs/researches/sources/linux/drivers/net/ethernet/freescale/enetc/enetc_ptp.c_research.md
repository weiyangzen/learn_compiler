# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_ptp.c

## Purpose
This file implements the ENETC PTP clock PCI driver. It registers a QorIQ PTP Hardware Clock backed by the ENETC PTP PCI function and exposes standard PTP clock operations through `ptp_qoriq`.

## Important APIs and Data Structures
- `enetc_ptp_caps` is a `struct ptp_clock_info` using QorIQ PTP callbacks for adjust/get/set/enable operations.
- `enetc_ptp_probe()` enables the PCI device, maps registers, allocates MSI-X, requests the PTP interrupt, and calls `ptp_qoriq_init()`.
- `enetc_ptp_remove()` frees the QorIQ PTP clock and PCI resources.
- PCI ID table matches `ENETC_DEV_ID_PTP`.

## Control Flow
Probe skips disabled OF nodes, enables PCI memory access, sets a 64-bit DMA mask, requests memory regions, enables bus mastering, allocates `struct ptp_qoriq`, maps the register BAR, allocates one MSI-X vector, requests the IRQ with `ptp_qoriq_isr`, initializes the PTP clock, and stores it as PCI drvdata.

Remove calls `ptp_qoriq_free()`, frees IRQ vectors, releases memory regions, disables the device, and frees the clock object.

## Dependencies
- Depends on `linux/fsl/ptp_qoriq.h`, PCI, OF, IRQ, and DMA APIs.
- Uses `ENETC_BAR_REGS` and `ENETC_DEV_ID_PTP` from ENETC hardware definitions.
- Ettool timestamp info in `enetc_ethtool.c` locates this PHC by OF node or PCI devfn.

## Integration Points
- Provides the PHC index used by ENETC netdevices for hardware timestamp reporting.
- Shares the PCI bus with ENETC PF/VF functions on supported platforms.
- Interrupt handling is delegated to QorIQ PTP code.

## Risks
- Probe has many resource stages and must unwind in exact reverse order.
- `enetc_ptp_remove()` relies on `ptp_qoriq_free()` to release IRQ resources initialized inside QorIQ PTP; mismatched ownership would leak mappings or IRQs.
- Disabled OF nodes intentionally skip probing, which may leave netdevices with software-only timestamp info.
- PHC lookup by other files assumes known device placement or a valid `ptp-timer` phandle.

## Test and Build Signals
- Build should include the QorIQ PTP dependency and the ENETC PTP PCI ID.
- Runtime tests should verify PHC registration, IRQ delivery, `ethtool -T` PHC index resolution, time get/set/adjust operations, disabled DT node behavior, and probe-failure unwind for IRQ/vector/map failures.
