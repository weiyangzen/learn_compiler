# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_ierb.h

## Purpose
This header declares the IERB registration API used by the ENETC PF driver to coordinate with the LS1028A IERB platform driver.

## Important APIs and Data Structures
- `enetc_ierb_register_pf(struct platform_device *pdev, struct pci_dev *pf_pdev)` is the only declared API.
- The API accepts the IERB platform device and an ENETC PF PCI device, allowing the implementation to derive the ENETC port and program per-port IERB settings.

## Control Flow
The header has no runtime flow. It enables the PF code to call into `enetc_ierb.c` after locating the platform device from the device tree.

## Dependencies
- Includes are supplied by users of the header; the declaration refers to `struct platform_device` and `struct pci_dev`.
- Implemented by `enetc_ierb.c` and consumed by `enetc_pf.c`.

## Integration Points
- Included by the legacy PF driver.
- Bridges the PCI PF lifecycle with a platform driver that owns shared IERB registers.

## Risks
- Because the header only declares the function, callers must handle `-EPROBE_DEFER`, `-ENODEV`, and other implementation errors correctly.
- The API exposes platform and PCI device pointers directly, so misuse with the wrong platform device would result in invalid register programming.

## Test and Build Signals
- Build validation is primarily symbol visibility and type checking across PF and IERB compilation units.
- Runtime behavior is tested through the PF driver path that calls the function during probe.
