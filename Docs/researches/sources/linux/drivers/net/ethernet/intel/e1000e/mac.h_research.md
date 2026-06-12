# Research: sources/linux/drivers/net/ethernet/intel/e1000e/mac.h

## Purpose

`mac.h` declares the generic MAC helper API implemented in `mac.c`. It is the interface used by family-specific e1000e code to install common bus, link, address-filter, flow-control, LED, semaphore, PCIe, and adaptive IFS routines into device operation tables.

## Important APIs and Data Structures

- Link declarations cover copper, fiber, serdes, generic setup, fiber/serdes setup, flow-control configuration, forced MAC flow control, collision distance, and speed/duplex readers.
- Address/filter declarations cover receive address initialization, RAR set/count, multicast list update, VLAN filter clear/write, and alternate MAC address handling.
- Hardware utility declarations cover PCIe bus info, LAN ID selection, hardware semaphore get/put, NVM auto-read completion, PCIe no-snoop, PCIe master disable, and hardware counter clearing.
- LED declarations cover ID LED initialization, setup, cleanup, blink, on, and off.
- Adaptive IFS declarations cover reset and update.

The file does not define data structures itself, but every prototype operates on `struct e1000_hw` and many depend on fields inside `hw->mac`, `hw->phy`, `hw->bus`, `hw->fc`, and `hw->nvm`.

## Control Flow

This header has no executable control flow. Its declarations form the callable surface used when device-specific modules populate operation tables or invoke generic helper steps during reset, initialization, link changes, address programming, or diagnostics.

## Dependencies

The header assumes prior availability of `struct e1000_hw`, integer typedefs, and driver constants from e1000e common headers. It must stay synchronized with `mac.c`, and with operation-table consumers that assign these functions to `struct e1000_mac_operations`.

## Integration Points

- `ich8lan.c` uses many of these helpers in its MAC operation table and initialization flow.
- Other e1000e family files can reuse these helpers to avoid duplicating generic MAC behavior.
- The prototypes are a compile-time contract between generic MAC code and device-specific setup code.

## Risks

- Prototype drift from `mac.c` or operation-table signatures causes build failures.
- Adding or changing a declaration without understanding callback expectations can lead to incorrect operation-table assignment.
- Since all functions operate on mutable hardware state through `struct e1000_hw`, callers must satisfy locking, reset-state, and media-type assumptions documented in implementations.

## Test and Build Signals

- The main signal is successful driver compilation with all generic helpers declared and referenced consistently.
- Indirect runtime signals come from any device path that uses the declared helpers: link setup, flow-control negotiation, RAR/MTA/VFTA programming, LED control, NVM/PHY semaphore use, and PCIe reset handling.
