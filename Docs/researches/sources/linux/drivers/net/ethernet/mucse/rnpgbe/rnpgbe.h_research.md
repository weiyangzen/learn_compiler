# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe.h

## Purpose

`rnpgbe.h` is the shared private header for the Mucse 1GbE PCI driver. It defines board IDs, core private structures, firmware notification mode, public helper prototypes, PCI device IDs, and the basic MMIO write helper.

## Important APIs/data structures

- `enum rnpgbe_boards` distinguishes `board_n500` and `board_n210`.
- `struct mucse_mbx_info` stores mailbox timing, request/ack snapshots, lock, and firmware/PF mailbox register bases.
- `struct mucse_hw` stores MMIO base, PCI device, mailbox info, port, and PF/VF number.
- `struct mucse` is the `netdev_priv()` state containing the netdev, PCI device, hardware state, and minimal statistics.
- Prototypes cover MAC retrieval, hardware reset, firmware notification, and hardware initialization.
- PCI IDs define supported Mucse N500 and N210 variants.

## Control flow

- This header has no runtime flow.
- `rnpgbe_main.c` allocates `struct mucse`, fills `struct mucse_hw`, and calls helper APIs declared here.
- Mailbox and chip files use the shared structures to coordinate firmware commands.

## Dependencies

- Includes Linux type and mutex definitions.
- Used by all local `rnpgbe` C files and mailbox headers.
- Requires `hw_addr` to be valid before `mucse_hw_wr32()` is used.

## Integration points

- Bridges PCI probe state, mailbox transport, firmware command wrappers, and netdev operations.
- PCI IDs feed the PCI device table in `rnpgbe_main.c`.
- Board enum values are stored in PCI `driver_data` and interpreted by `rnpgbe_init_hw()`.

## Risks

- The state structures are small and currently omit real Tx/Rx ring state; datapath expansion will require ABI-sensitive private layout changes.
- `mucse_hw_wr32()` is a direct macro with no bounds checking or readback.
- `hw->port` is currently initialized to zero by chip setup, so multi-port behavior depends on future expansion.

## Test/build signals

- Compile coverage should confirm all C files agree on structure members and prototypes.
- Runtime signals include successful board-type dispatch, mailbox initialization, and PCI ID matching for supported devices.
