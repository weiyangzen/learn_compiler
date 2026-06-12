# Research: sources/linux/drivers/media/platform/broadcom/bcm2835-unicam-regs.h

## Purpose
This header defines BCM2835/VideoCore4 Unicam register offsets and bitfields used by the Unicam capture driver.

## Important APIs/data structures
The header exposes offsets for core control/status, analog lane control, clock/data lane registers, interrupt control/status, image buffer DMA registers, embedded-data DMA registers, and miscellaneous registers. Bitfields cover CSI/CCP2 mode selection, lane enable/reset/termination, interrupt status masks, packing and unpacking modes, embedded-data controls, packet compare configuration, and FIFO flags.

## Control flow
There is no executable flow. `bcm2835-unicam.c` uses these macros to build register values during RX startup, DMA buffer programming, interrupt clearing, metadata enablement, packing setup, and hardware disable.

## Dependencies
It includes `<linux/bits.h>` for `BIT()` and `GENMASK()`. The definitions are local hardware ABI for the Broadcom Unicam C driver.

## Integration points
The register constants are used by helper functions such as `unicam_reg_write_field()`, `unicam_start_rx()`, `unicam_start_metadata()`, `unicam_disable()`, and `unicam_isr()`. They also encode packed/unpacked Bayer handling and embedded metadata capture support.

## Risks
Any mismatch between these masks and the SoC's Unicam revision can break lane startup, DMA addressing, interrupt handling, or embedded-data capture. Some values are derived from vendor drops and Android kernel headers, so careful review is needed before changing them.

## Test/build signals
Compile success of `bcm2835-unicam.c` verifies macro availability. Runtime indicators include successful lane initialization, frame start/end interrupts, correct write-pointer movement, valid image/metadata buffers, and clean disable without persistent status errors.
