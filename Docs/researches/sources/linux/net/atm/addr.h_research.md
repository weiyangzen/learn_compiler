# Research: sources/linux/net/atm/addr.h

## Purpose
`addr.h` declares the local ATM address registry API implemented by `addr.c`.

## Important APIs and Data Structures
The header exposes `atm_reset_addr()`, `atm_add_addr()`, `atm_del_addr()`, and `atm_get_addr()`. All functions operate on `struct atm_dev` and use `enum atm_addr_type_t` to select the local or LECS address list.

## Control Flow
This header has no executable control flow. It provides prototypes so ATM common, ioctl, resource, or driver-facing code can manipulate ATM service addresses consistently.

## Dependencies
It includes `<linux/atm.h>` and `<linux/atmdev.h>` for `struct sockaddr_atmsvc`, `struct atm_dev`, and address type definitions.

## Integration Points
The prototypes connect the ATM core address registry to userspace ioctl paths and device management code. `addr.c` is compiled into the ATM composite object listed in `net/atm/Makefile`.

## Risks
Any signature change here requires coordinated changes across ATM core users. The `atm_get_addr()` prototype uses a userspace pointer and size, so callers must pass validated userspace buffers.

## Test and Build Signals
Build signals are compiler coverage of all callers with `CONFIG_ATM`. Header correctness is primarily validated by successful ATM core builds and ioctl paths that call these functions.
