# Research: sources/linux/drivers/net/wireless/silabs/wfx/fwio.c

## Purpose
`fwio.c` initializes WFX hardware and securely uploads firmware through the chip download control area.

## Important APIs/Data Structures
The public API is `wfx_init_device()`. Internal helpers manage firmware request/keyset matching, NCP status polling, SRAM writes with DMA-safe bounce buffers, FIFO block upload, boot status printing, GPR initialization, and secure boot handshakes.

## Control Flow
`wfx_init_device()` configures direct-access and byte order, validates the CONFIG register, initializes GPRs, wakes the WLAN CPU, releases reset, loads secure firmware, and enables data IRQs. Secure firmware loading exchanges DCA status values, selects a keyset-specific `.sec` file, writes signature/hash/version/image size, streams 1 KB blocks into the download FIFO, waits for authentication, and commands the chip to jump.

## Dependencies
It depends on firmware loading APIs, hex parsing, bitfield macros, `hwio` SRAM/config/control accessors, and platform data firmware paths from `main.h`.

## Integration Points
Probe calls this before waiting for firmware startup indication and before PDS configuration.

## Risks
Firmware format, keyset matching, DCA magic values, block alignment, and DMA-safe memory are critical. Timeouts or incorrect byte order can leave the chip unbooted. Legacy and secure ROM behaviors are both handled and should be preserved.

## Test/Build Signals
Signals include successful firmware request, keyset match, bootloader label reads, startup indication after upload, and informative secure boot errors on bad firmware.
