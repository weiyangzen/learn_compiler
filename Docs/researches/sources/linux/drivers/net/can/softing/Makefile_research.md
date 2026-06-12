# Research: sources/linux/drivers/net/can/softing/Makefile

## Purpose
This Makefile links the Softing generic platform driver and optional PCMCIA wrapper according to Kconfig selections.

## Important APIs/data structures
`softing-y := softing_main.o softing_fw.o` composes the generic `softing.o` object. `obj-$(CONFIG_CAN_SOFTING)` builds that generic object, and `obj-$(CONFIG_CAN_SOFTING_CS)` builds the PCMCIA wrapper `softing_cs.o`.

## Control flow
There is no runtime flow. At build time Kbuild links firmware/DPRAM helpers and netdev/platform logic into one generic module, while keeping PCMCIA card enumeration separate.

## Dependencies
The object composition requires cross-file symbols declared in `softing.h`: `softing_main.o` calls firmware helpers, and `softing_fw.o` calls RX delivery/startstop helpers. Kconfig ensures the PCMCIA object is only built when generic support is available.

## Integration points
The build split mirrors runtime architecture. `softing_cs.o` creates platform devices named `softing`, and `softing.o` owns those platform devices, firmware boot, and CAN netdevices.

## Risks
Removing either generic object would break internal symbol resolution. Adding another bus wrapper should use a separate `obj-*` target and provide compatible platform data instead of merging bus code into `softing.o`.

## Test/build signals
Successful module link of `softing.o` proves `softing_main.o` and `softing_fw.o` internal references match. With `CONFIG_CAN_SOFTING_CS`, modpost should also build `softing_cs.o` with its PCMCIA IDs and firmware metadata.
