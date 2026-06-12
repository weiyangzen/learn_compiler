# Research: sources/linux/net/bluetooth/rfcomm/Kconfig

## Purpose
`rfcomm/Kconfig` exposes configuration switches for the Bluetooth RFCOMM protocol layer and optional RFCOMM TTY emulation.

## Important APIs/Data Structures
- `config BT_RFCOMM` is a tristate option depending on `BT_BREDR`. It enables RFCOMM stream transport for services such as Dialup Networking and OBEX.
- `config BT_RFCOMM_TTY` is a bool depending on `BT_RFCOMM` and `TTY`. It enables `/dev/rfcomm*` TTY emulation over RFCOMM channels.

## Control Flow
There is no runtime flow. Kconfig selection controls whether `rfcomm.o` is built into the kernel, built as a module, or omitted, and whether `tty.o` is included in that object.

## Dependencies
RFCOMM requires BR/EDR Bluetooth support. The TTY layer additionally requires the kernel TTY subsystem.

## Integration Points
The options are consumed by `rfcomm/Makefile`, C preprocessor checks in `rfcomm/sock.c`, and initialization paths in `rfcomm/core.c`. `BT_RFCOMM` also exposes the `bt-proto-3` module alias from the RFCOMM module.

## Risks
Disabling `BT_RFCOMM_TTY` removes ioctl-backed TTY device creation support, so socket ioctl fallback behavior changes to `-EOPNOTSUPP`. Since `BT_RFCOMM_TTY` is bool while `BT_RFCOMM` is tristate, combinations with RFCOMM as a module need build coverage.

## Test/Build Signals
Build matrix coverage should include `BT_RFCOMM=n`, `m`, and `y`, plus `BT_RFCOMM_TTY=y` and disabled. Runtime signals include successful registration of RFCOMM sockets and optional TTY driver initialization.
