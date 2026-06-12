# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_chip.c

## Purpose

`rnpgbe_chip.c` contains chip-level helper routines for Mucse adapters. It selects board-specific mailbox base addresses, initializes mailbox parameters, requests firmware reset, sends power notifications, and obtains the permanent MAC address from firmware.

## Important APIs/data structures

- `rnpgbe_get_permanent_mac()` calls `mucse_mbx_get_macaddr()` and validates the returned Ethernet address.
- `rnpgbe_reset_hw()` disables DMA AXI via `RNPGBE_DMA_AXI_EN` and asks firmware to reset hardware.
- `rnpgbe_send_notify()` dispatches firmware notification modes, currently only `mucse_fw_powerup`.
- `rnpgbe_init_n500()` and `rnpgbe_init_n210()` set firmware/PF control and shared-memory bases.
- `rnpgbe_init_hw()` sets common mailbox offsets, dispatches board initialization, and calls `mucse_init_mbx_params_pf()`.

## Control flow

- During PCI probe, `rnpgbe_add_adapter()` calls `rnpgbe_init_hw()` with board type from the PCI ID table.
- Hardware init sets `hw->port` to zero, assigns common mailbox offsets, chooses N500 or N210 base registers, and resets mailbox software state from hardware.
- Power-up notification, firmware sync, reset, and MAC retrieval are then called by probe through the exported helpers.

## Dependencies

- Depends on `rnpgbe.h` structures and PCI/device logging.
- Uses board register constants from `rnpgbe_hw.h`.
- Uses low-level mailbox declarations from `rnpgbe_mbx.h` and firmware command wrappers from `rnpgbe_mbx_fw.h`.
- Uses `is_valid_ether_addr()` for MAC validation.

## Integration points

- Provides the hardware abstraction called by `rnpgbe_main.c`.
- Supplies initialized mailbox layout required by `rnpgbe_mbx.c`.
- Converts firmware command errors into probe failures or warnings depending on caller policy.

## Risks

- Unknown board types fail with `-EINVAL`; PCI table and enum values must stay synchronized.
- `hw->port` is forced to zero, which is risky for multi-port devices unless firmware/PF numbering covers port selection elsewhere.
- Reset disables `RNPGBE_DMA_AXI_EN` before firmware reset; incorrect ordering could affect future DMA datapaths.
- MAC validation rejects invalid firmware data but lets the caller choose a random MAC only for `-EINVAL`.

## Test/build signals

- Build should resolve all mailbox firmware wrapper symbols from `rnpgbe_mbx_fw.c`.
- Probe should log successful firmware sync/reset and either a valid permanent MAC or the documented random-MAC fallback.
- Board coverage should include N500 and N210 PCI IDs to verify mailbox base selection.
