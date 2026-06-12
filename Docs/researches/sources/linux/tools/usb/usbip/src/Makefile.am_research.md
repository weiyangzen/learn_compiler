# Research: sources/linux/tools/usb/usbip/src/Makefile.am

## Purpose

Automake recipe for usbip command-line programs.

## Important APIs/Data Structures

`AM_CPPFLAGS`, `AM_CFLAGS`, `LDADD`, `sbin_PROGRAMS`, `usbip_SOURCES`, and `usbipd_SOURCES` are the important variables.

## Control Flow

Automake builds `usbip` and `usbipd`, includes the library headers, injects the configured usb.ids path, and links both programs against `libusbip.la`.

## Dependencies

It depends on the configured libsrc build, generated config substitutions, and all listed command/daemon sources.

## Integration Points

This file connects the client command implementations and daemon to the shared usbip library.

## Risks

Adding a new command source without updating `usbip_SOURCES` leaves it unbuilt. `usbipd` carries its own copy of network source inclusion through `usbip_network.c`.

## Test/Build Signals

Successful `make` emits `usbip` and `usbipd` under the build tree.
