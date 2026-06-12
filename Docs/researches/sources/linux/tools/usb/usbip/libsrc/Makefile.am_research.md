# Research: sources/linux/tools/usb/usbip/libsrc/Makefile.am

## Purpose

Automake recipe for building the shared `libusbip.la` library.

## Important APIs/Data Structures

Important variables are `libusbip_la_CPPFLAGS`, `libusbip_la_CFLAGS`, `libusbip_la_LDFLAGS`, `lib_LTLIBRARIES`, and `libusbip_la_SOURCES`.

## Control Flow

Automake compiles the listed library sources with the configured usb.ids path and extra warning flags, then links a Libtool library with configured version-info.

## Dependencies

It depends on headers and C sources in `libsrc`, `@USBIDS_DIR@`, `@EXTRA_CFLAGS@`, and `@LIBUSBIP_VERSION@` from configure.

## Integration Points

`src/Makefile.am` links the usbip front-end and daemon against this library.

## Risks

Adding library code without updating `libusbip_la_SOURCES` leaves it out of the build. Public ABI changes should be reflected in library version-info policy.

## Test/Build Signals

Successful `make` builds `libusbip.la` without warnings promoted to errors.
