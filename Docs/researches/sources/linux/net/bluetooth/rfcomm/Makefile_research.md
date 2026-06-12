# Research: sources/linux/net/bluetooth/rfcomm/Makefile

## Purpose
`rfcomm/Makefile` defines how the Bluetooth RFCOMM layer is built.

## Important APIs/Data Structures
- `obj-$(CONFIG_BT_RFCOMM) += rfcomm.o` builds the aggregate RFCOMM object when configured.
- `rfcomm-y := core.o sock.o` always includes the protocol state machine and socket layer.
- `rfcomm-$(CONFIG_BT_RFCOMM_TTY) += tty.o` conditionally includes the TTY emulation layer.

## Control Flow
There is no runtime flow. The file controls link composition based on Kconfig symbols.

## Dependencies
It depends on `BT_RFCOMM` and `BT_RFCOMM_TTY` from `rfcomm/Kconfig`. The aggregate object expects `core.o` to provide module init/exit and `sock.o`/`tty.o` to provide initialization helpers called by the core.

## Integration Points
This Makefile integrates the RFCOMM subdirectory into the parent Bluetooth build. The resulting `rfcomm.o` module/object exports the RFCOMM protocol implementation and optional TTY support.

## Risks
If `tty.o` is omitted, any references to TTY helpers must be compiled out or provided as stubs. The order of `core.o sock.o tty.o` matters for link-time symbol resolution only insofar as all referenced helpers are present.

## Test/Build Signals
Build with `CONFIG_BT_RFCOMM=y/m` and with `CONFIG_BT_RFCOMM_TTY` toggled. Link errors here are good indicators of missing conditional guards between `sock.c`, `core.c`, and `tty.c`.
