# Research: sources/linux/drivers/media/usb/ttusb-dec/Kconfig

## Purpose
Kconfig entry for Technotrend/Hauppauge USB DEC DVB devices such as DEC2000-t and DEC3000-s.

## Important APIs/Data Structures
- `config DVB_TTUSB_DEC` controls the DEC USB driver and companion frontend shim.
- It is `tristate` and selects `CRC32`.

## Control Flow
There is no runtime control flow. Configuration requires DVB core, USB, input, and PCI support; the resulting symbol controls whether `ttusb_dec.o` and `ttusbdecfe.o` are built.

## Dependencies
Depends on `DVB_CORE`, `USB`, `INPUT`, and `PCI`; selects `CRC32` used by firmware/command handling. The help text documents required external firmware retrieval for DEC variants.

## Integration Points
Feeds the local Makefile and captures user-visible firmware requirements. The input dependency aligns with optional remote-control support in `ttusb_dec.c`.

## Risks
Firmware availability is essential at runtime but not enforceable by Kconfig. Missing `CRC32` would break command or boot support. The broad `INPUT` dependency can hide the driver in minimal DVB configurations.

## Test/Build Signals
`CONFIG_DVB_TTUSB_DEC=m` should build both objects into modules/objects. Runtime probe should request the expected DEC firmware and register DVB/input resources when available.
