# Research: sources/linux/drivers/platform/x86/xo1-rfkill.c

## Purpose
`xo1-rfkill.c` provides a software rfkill switch for OLPC XO-1 WLAN by sending embedded-controller commands that hold or release the WLAN reset line.

## Important APIs/Data Structures
The driver uses a single static state flag `card_blocked`, `rfkill_set_block()` as the rfkill callback, a `struct rfkill_ops`, and a platform driver named `xo1-rfkill`.

## Control Flow
Probe allocates an rfkill device of type WLAN, registers it, and stores it in platform driver data. When userspace changes block state, `rfkill_set_block()` checks for no-op transitions, chooses `EC_WLAN_ENTER_RESET` or `EC_WLAN_LEAVE_RESET`, sends it through `olpc_ec_cmd()`, and updates `card_blocked` only on success. Remove unregisters and destroys the rfkill object.

## Dependencies
The driver depends on the platform bus, rfkill core, and OLPC EC command interface from `linux/olpc-ec.h`.

## Integration Points
The platform device is matched by name or module alias `platform:xo1-rfkill`. Userspace controls WLAN block state through the standard rfkill interface, while the EC performs the actual reset-line control.

## Risks
`card_blocked` is global and assumes a single device instance. The software state only changes after successful EC commands, but it is not initialized from hardware state during probe. EC command failure leaves userspace-visible state potentially inconsistent with requested operation.

## Test/Build Signals
Build coverage requires rfkill and OLPC EC support. Runtime tests should register the rfkill device, toggle block/unblock, verify corresponding EC commands, confirm repeated same-state requests are no-ops, and ensure remove unregisters cleanly.
