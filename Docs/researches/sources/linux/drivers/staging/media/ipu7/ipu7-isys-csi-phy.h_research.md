# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-csi-phy.h

## Purpose
Declares CSI PHY mode constants and power lifecycle functions for IPU7 ISYS CSI2 ports.

## Important APIs/Data Structures
`PHY_MODE_DPHY` and `PHY_MODE_CPHY` identify the physical signaling mode. The public API consists of `ipu7_isys_csi_phy_powerup()` and `ipu7_isys_csi_phy_powerdown()` on `struct ipu7_isys_csi2`.

## Control Flow
No flow is implemented here. Callers power up the PHY before streaming a CSI2 receiver and power it down during teardown.

## Dependencies
Forward-declares `struct ipu7_isys`; the prototypes use `struct ipu7_isys_csi2`, which is expected to be declared by including CSI2 headers before or alongside this header.

## Integration Points
Implemented by `ipu7-isys-csi-phy.c` and consumed by ISYS CSI2 receiver code.

## Risks
The header does not forward-declare `struct ipu7_isys_csi2`, relying on include order. This can cause warnings or build errors if included standalone under stricter settings.

## Test/Build Signals
Compilation with CSI2 users validates include ordering. Runtime validation is successful PHY powerup/powerdown around CSI capture.
