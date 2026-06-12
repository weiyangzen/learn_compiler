# Research: sources/linux/drivers/usb/gadget/function/u_ether_configfs.h

## Purpose
This header provides macro templates for configfs attributes shared by USB Ethernet gadget functions.

## Important APIs and Data Structures
The macros generate configfs item operations and attributes for `dev_addr`, `host_addr`, `qmult`, `ifname`, and generic writable `u8` fields. They assume each function has an `f_<name>_opts` type, a `to_f_<name>_opts()` converter, a `net` member, a `lock`, and a `refcnt`.

## Control Flow
Generated show methods lock the function options, call `u_ether.c` getters or read an option byte, and unlock. Store methods lock, reject changes that are unsafe while referenced for most link identity attributes, parse input where needed, call the corresponding setter, and return either the input length or an error.

## Dependencies
The macros depend on configfs attribute helpers, mutexes, `PAGE_SIZE`, parsing helpers such as `kstrtou8()`, and the exported Ethernet helpers for MAC, qmult, and interface name management.

## Integration Points
Ethernet function implementations include this file to avoid duplicating configfs boilerplate. It ties per-function option structs to the shared netdev properties maintained by `u_ether.c`.

## Risks
The macros rely on strict naming conventions; a function with differently named option types or converters will fail at compile time. Refcount checks differ by attribute, so new uses must decide whether active-instance mutation is allowed. The generic `u8` parser uses `sscanf()` with hex formatting and does not enforce a refcount barrier.

## Test and Build Signals
Build signals are macro expansion success in ECM/EEM/NCM/RNDIS/subset users. Runtime signals include configfs show/store behavior for MAC addresses, qmult, ifname, proper `-EBUSY` while active, and correct release of function instances through generated item operations.
