# Research: sources/linux/drivers/media/firewire/Makefile

## Purpose
Specifies how the FireDTV driver objects are built into the `firedtv` composite object.

## Important APIs/Data Structures
- `obj-$(CONFIG_DVB_FIREDTV) += firedtv.o` gates the module or built-in object.
- `firedtv-y` includes `firedtv-avc.o`, `firedtv-ci.o`, `firedtv-dvb.o`, `firedtv-fe.o`, and `firedtv-fw.o`.
- `firedtv-$(CONFIG_DVB_FIREDTV_INPUT) += firedtv-rc.o` conditionally adds remote-control support.

## Control Flow
Kbuild assembles `firedtv.o` from the fixed core objects whenever the main Kconfig symbol is enabled. The RC object is appended only when input support is selected.

## Dependencies
Depends on Kconfig symbols from the adjacent `Kconfig` file and on the source files sharing declarations through `firedtv.h`.

## Integration Points
This file ties together FireWire transport, AV/C command handling, DVB registration, frontend ops, CI support, and optional RC input into one driver.

## Risks
Because the driver is a composite object, missing prototypes or mismatched conditional declarations can surface only under specific Kconfig combinations, especially with `DVB_FIREDTV_INPUT`.

## Test/Build Signals
Build with `CONFIG_DVB_FIREDTV=y/m` and with input support both enabled and disabled. Verify `firedtv-rc.o` appears only in the enabled case and that the core object links all required cross-file symbols.
