# Research: sources/linux/drivers/watchdog/ebc-c384_wdt.c

## Purpose
This file implements a watchdog-core ISA driver for the WinSystems EBC-C384 single-board computer. The watchdog is controlled through fixed I/O ports.

## Important APIs/data structures
The driver uses a dynamically allocated `struct watchdog_device` in `ebc_c384_wdt_probe`. Operations are start, stop, and set_timeout. Constants define fixed base port `0x564`, configuration port, pet port, default timeout, and maximum timeout.

## Control flow
Module init checks DMI board name `EBC-C384 SBC` before registering an ISA driver. Probe reserves the fixed I/O range, initializes watchdog metadata and timeout bounds, applies nowayout and module timeout, and registers the watchdog. Set_timeout selects second mode for values up to 255 seconds or minute mode for larger values, rounding upward to full minutes. Start writes the encoded timeout to the pet port; stop writes zero to the pet port.

## Dependencies
The driver depends on DMI matching, ISA driver registration, I/O port access, resource reservation, watchdog core, and module parameters.

## Integration points
It registers one ISA device instance only after DMI confirmation. Timeout programming is split between watchdog core's user-facing seconds and hardware's seconds/minutes mode.

## Risks
The hardware has fixed ports, so incorrect DMI matches or resource conflicts are significant. Large timeouts lose precision because they are rounded to minute granularity. There is no explicit ping op; watchdog core uses start/keepalive semantics through available ops.

## Test/build signals
Build requires ISA and DMI support. Runtime testing should verify DMI gating, I/O region reservation, timeout rounding at the 255-second boundary, stop behavior, and watchdog registration failure cleanup.
