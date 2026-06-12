# Research: sources/linux/tools/firewire/Makefile

## Purpose

`Makefile` builds and installs `nosy-dump`, a userspace decoder for the FireWire nosy snoop driver.

## Important APIs and Data Structures

- `nosy-dump-version = 0.4` is compiled into the binary through `-DVERSION=...`.
- `CPPFLAGS` includes `../../drivers/firewire` so `nosy-user.h` is available.
- `LDLIBS = -lpopt` links command-line parsing support.
- `nosy-dump` depends on `nosy-dump.o` and `decode-fcp.o`.

## Control Flow

The default target builds `nosy-dump` from the two objects using per-target flags. `clean` removes local objects and the binary. `install` copies the binary into `$(prefix)/bin/nosy-dump`.

## Dependencies

The build depends on GCC-compatible `CC`, libpopt headers/libraries, FireWire constants/UAPI headers, and the driver-local `nosy-user.h` include.

## Integration Points

This file connects the standalone tool sources with the FireWire driver header and the system install path used by kernel tools.

## Risks

The include path reaches into `drivers/firewire`, so source-tree layout changes can break the tools build. Missing libpopt development files fail the link. The Makefile is simpler than newer tools builds and does not honor the same `OUTPUT` machinery used by several neighboring directories.

## Test and Build Signals

A successful `make -C sources/linux/tools/firewire` produces `nosy-dump`. Link failures usually indicate missing `-lpopt`; compile failures often indicate missing FireWire driver headers or constants.
