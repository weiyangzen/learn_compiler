# Research: sources/linux/tools/usb/ffs-aio-example/multibuff/host_app/Makefile

## Purpose
This Makefile builds the multibuffer FunctionFS host-side test program from `test.c`.

## Important APIs/Data Structures
It defines `CC`, `LIBUSB_CFLAGS`, `LIBUSB_LIBS`, `WARNINGS`, `CFLAGS`, and `LDFLAGS`. The default target is `all: test`.

## Control Flow
`pkg-config` supplies libusb compiler and linker flags. The pattern rule `%: %.c` compiles any matching C file to an executable with warnings enabled. `clean` removes the `test` binary.

## Dependencies
It depends on gcc by default, pkg-config, and libusb-1.0 development files.

## Integration Points
The generated `test` program pairs with `device_app/aio_multibuff.c` to exercise bulk transfers from a FunctionFS gadget.

## Risks
The Makefile is intentionally standalone and does not inherit kernel tools build variables. Cross-compilation requires overriding `CC` and ensuring `pkg-config` resolves target libusb flags.

## Test/Build Signals
Running `make` in the host_app directory should produce `test`; `make clean` removes it. Runtime success depends on a connected gadget with vendor/product IDs expected by `test.c`.
