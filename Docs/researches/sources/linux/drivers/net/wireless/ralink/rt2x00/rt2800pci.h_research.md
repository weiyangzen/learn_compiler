# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800pci.h

## Purpose
`rt2800pci.h` is the small PCI-specific RT2800 header. It names the supported firmware files and firmware image base used by the PCI/PCIe driver.

## Important APIs/Data Structures
The file defines `FIRMWARE_RT2860`, `FIRMWARE_RT3290`, and `FIRMWARE_IMAGE_BASE`. There are no structures or functions in this header.

## Control Flow
`rt2800pci.c` uses `FIRMWARE_RT3290` for RT3290 chips and `FIRMWARE_RT2860` for other PCI RT2800 chips. The firmware writer uses `FIRMWARE_IMAGE_BASE` as the MMIO destination for the firmware image.

## Dependencies
The header is included by the PCI driver and depends only on ordinary preprocessor definitions. Its constants are interpreted together with RT2800 PBF/firmware upload register handling in the C file.

## Integration Points
The firmware constants integrate with the kernel firmware loader through `MODULE_FIRMWARE()` and `request_firmware()` in the generic rt2x00 firmware path. The image base integrates with PCI MMIO multiwrite operations during firmware upload.

## Risks
Wrong firmware names cause probe/start failures when `REQUIRE_FIRMWARE` is set. A wrong image base would write firmware to the wrong device memory region. Because the names are user-visible firmware ABI, renaming requires coordination with linux-firmware packaging.

## Test/Build Signals
Build signal is successful inclusion by `rt2800pci.c`. Runtime signals are firmware requests for the expected filename and successful firmware upload before radio initialization.
