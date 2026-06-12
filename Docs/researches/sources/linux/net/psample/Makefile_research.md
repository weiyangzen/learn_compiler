# Research: sources/linux/net/psample/Makefile

## Purpose

The psample Makefile connects `CONFIG_PSAMPLE` to the single implementation object for the packet sampling generic netlink channel.

## Important APIs and Data Structures

The only build rule is `obj-$(CONFIG_PSAMPLE) += psample.o`.

## Control Flow

There is no runtime control flow. Kbuild includes `psample.o` when `CONFIG_PSAMPLE` is built in or modular, and omits it otherwise.

## Dependencies

The Makefile depends on the `PSAMPLE` Kconfig symbol. The object itself pulls in generic netlink, skbuff, net namespace, and optional IP tunnel metadata helpers.

## Integration Points

This file is the build integration point for the exported APIs in `psample.c`, including group reference management and sample multicast emission.

## Risks

The rule is simple; risk is mostly configuration coverage. If callers are built while `PSAMPLE` is disabled or modular in an incompatible way, symbol resolution or feature availability can fail elsewhere.

## Test and Build Signals

Build signals are successful `PSAMPLE=y` and `PSAMPLE=m` builds with clean `modpost`. Runtime signals include loading the `psample` module and observing generic netlink family availability.
