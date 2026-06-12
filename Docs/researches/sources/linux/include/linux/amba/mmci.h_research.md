# Research: sources/linux/include/linux/amba/mmci.h

## Purpose
This header defines platform data for ARM PrimeCell MMCI/PL180 MMC host controllers.

## Important APIs/Data Structures
`struct mmci_platform_data` contains an OCR voltage mask and an optional card-present status callback.

## Control Flow
Platform code supplies voltage capabilities and, when no GPIO card-detect line is available, a status callback. The MMCI driver uses the OCR mask during host setup and calls `status()` to determine card presence.

## Dependencies
It depends on `linux/mmc/host.h` for MMC voltage masks and host types.

## Integration Points
AMBA MMCI platform registration and board-specific card-detect logic use this data.

## Risks
Incorrect OCR masks advertise unsupported voltages. A missing or wrong status callback causes false insertion/removal state when GPIO detection is unavailable.

## Test/Build Signals
Signals include MMCI driver build, card-detect behavior, voltage negotiation, and MMC/SD card enumeration.
