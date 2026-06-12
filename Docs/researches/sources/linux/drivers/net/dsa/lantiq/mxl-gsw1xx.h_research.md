# Research: sources/linux/drivers/net/dsa/lantiq/mxl-gsw1xx.h

## Purpose
This header defines register offsets, bit fields, constants, and port identities for standalone MaxLinear GSW1xx switches used by `mxl-gsw1xx.c`.

## Important APIs/Data Structures
- `GSW1XX_PORTS`, `GSW150_PORTS`, `GSW1XX_MII_PORT`, and `GSW1XX_SGMII_PORT` define port topology.
- `GSW1XX_SMDIO_BADR` and `GSW1XX_SMDIO_BADR_UNKNOWN` support the MDIO base-window access scheme.
- SGMII/TBI/PCS register macros define autonegotiation, link state, speed, duplex, pause, PHY lane, and buffer reset controls.
- Base-address macros split switch, RGMII, GPIO, MMDIO, shell, and clock register regions.
- Shell ID fields validate manufacturer and part numbers.
- RGMII slew and SGMII clock macros configure board-level signaling and 1G/2.5G SerDes clocks.

## Control Flow
This file has no runtime control flow. It provides named constants used by the GSW1xx driver during probe, regmap creation, PCS setup, GPIO muxing, link state reporting, and phylink configuration.

## Dependencies
It includes bitfield helpers for `FIELD_GET()` and `FIELD_PREP()` users. The constants are consumed by `mxl-gsw1xx.c` and indirectly by the shared GSWIP common code through hardware descriptors.

## Integration Points
The header anchors the GSW1xx-specific part of the common GSWIP stack. Its base addresses are passed to `gsw1xx_regmap_init()`, and its PCS/shell/clock fields are used by phylink PCS operations and chip validation.

## Risks
Incorrect register bases or field masks would affect all MDIO-windowed access. Port constants are baked into CPU-port and PCS-selection policy, so changes must be matched to hardware descriptors. SerDes polarity, reset, and clock fields are sensitive to board design and interface mode.

## Test/Build Signals
Compilation of `mxl-gsw1xx.c` validates macro availability. Runtime signals include successful shell ID reads, correct SGMII link state decoding, stable 1G/2.5G PCS configuration, and correct port count/CPU-port validation for each matched chip.
