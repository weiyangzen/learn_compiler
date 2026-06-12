# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/hrt/mipi_backend_defs.h

## Purpose
Defines ISP2401 MIPI backend register offsets and bitfields.

## Important APIs/Data Structures
Builds on common backend definitions and provides backend control/status, packet LUT, compression, RAW16/RAW18, and custom decoder register constants.

## Control Flow
No runtime flow. Constants are used by CSI RX backend register access/state code.

## Dependencies
Depends on `mipi_backend_common_defs.h` style constants and hardware id definitions.

## Integration Points
Used by `csi_rx_private.h` when reading/dumping backend state and by configuration code programming packet handling.

## Risks
Backend register layout is silicon-specific. Incorrect constants can misroute packets or corrupt format decoding.

## Test/Build Signals
Build catches unresolved register macros. Runtime validation is correct backend state and successful image packet ingestion.
