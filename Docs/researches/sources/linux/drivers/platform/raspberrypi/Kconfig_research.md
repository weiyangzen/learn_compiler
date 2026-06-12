# Research: sources/linux/drivers/platform/raspberrypi/Kconfig

## Purpose
This Kconfig file defines Raspberry Pi VideoCore service support, including the VCHIQ core driver, optional userspace character-device interface, and MMAL-over-VCHIQ service.

## Important APIs/Data Structures
- `menuconfig BCM_VIDEOCORE` is the top-level VideoCore support switch and depends on OF plus Raspberry Pi firmware support or compile-test fallback.
- `config BCM2835_VCHIQ` enables the kernel VCHIQ messaging driver and implies `VCHIQ_CDEV`.
- `config VCHIQ_CDEV` optionally exposes the ioctl-based userspace character device.
- The file sources `drivers/platform/raspberrypi/vchiq-mmal/Kconfig`.

## Control Flow
When `BCM_VIDEOCORE` is enabled, the VCHIQ option becomes visible. Enabling VCHIQ requires DMA support and pulls in the character driver by implication unless overridden. The MMAL Kconfig is evaluated inside the VideoCore menu.

## Dependencies
The symbols depend on OF, Raspberry Pi firmware interfaces, HAS_DMA, and the nested MMAL Kconfig dependencies.

## Integration Points
These symbols drive the Raspberry Pi platform Makefile. `BCM2835_VCHIQ` builds the VCHIQ bus/core/platform pieces, `VCHIQ_CDEV` adds userspace ioctl support, and `BCM2835_VCHIQ_MMAL` builds the MMAL service under the subdirectory.

## Risks
The `COMPILE_TEST && !RASPBERRYPI_FIRMWARE` path allows build coverage without firmware runtime support, so successful compile-test does not imply boot-time functionality. Userspace libraries require `VCHIQ_CDEV`; disabling it leaves only kernel clients.

## Test/Build Signals
Expected build signals are `CONFIG_BCM_VIDEOCORE`, `CONFIG_BCM2835_VCHIQ`, optional `CONFIG_VCHIQ_CDEV`, and nested `CONFIG_BCM2835_VCHIQ_MMAL` selecting the corresponding objects.
