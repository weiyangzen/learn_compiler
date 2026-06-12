# Research: sources/linux/drivers/mtd/nand/raw/xway_nand.c

## Purpose

This file implements the Lantiq XWAY raw NAND platform driver. It binds to `lantiq,nand-xway`, programs the Lantiq EBU NAND registers, exposes a legacy `nand_chip` interface to the raw NAND core, and registers the discovered MTD device.

## Important APIs/Data Structures

- `struct xway_nand_data` owns the `nand_controller`, embedded `nand_chip`, EBU chip-select flags, and mapped NAND I/O window.
- `xway_cmd_ctrl()`, `xway_read_byte()`, `xway_read_buf()`, and `xway_write_buf()` provide the legacy command/address/data callbacks consumed by `nand_scan()`.
- `xway_select_chip()` serializes access with the global `ebu_lock` and toggles `NAND_CON_CE`/`NAND_CON_NANDM`.
- `xway_attach_chip()` sets the default soft ECC algorithm to Hamming when the core selected software ECC but left the algorithm unknown.
- `xway_nand_probe()` and `xway_nand_remove()` are the platform-driver lifecycle hooks.

## Control Flow

Probe allocates `xway_nand_data`, maps the platform memory resource, wires the OF node and MTD parent, installs legacy NAND callbacks, initializes the NAND controller, and stores driver data. It reads optional `lantiq,cs`, programs `EBU_ADDSEL1`, `LTQ_EBU_BUSCON1`, and `EBU_NAND_CON`, defaults the ECC engine to software, calls `nand_scan(&data->chip, 1)`, then registers the resulting MTD with `mtd_device_register()`. Command writes use address bits to assert ALE or CLE and busy-wait on `NAND_WAIT_WR_C`. Remove unregisters the MTD and calls `nand_cleanup()`.

## Dependencies

The driver depends on raw NAND core headers, platform-device and OF helpers, Lantiq SoC EBU helpers from `lantiq_soc.h`, MMIO accessors, and the shared `ebu_lock`. It is also coupled to the board/device-tree mapping of the NAND window and optional chip-select property.

## Integration Points

The integration surface is the platform bus match table for `lantiq,nand-xway`, the raw NAND core via `nand_controller_ops` and legacy callbacks, and the MTD device layer via `mtd_device_register()`. Device-tree partition parsing, if present, happens later through the MTD registration path rather than in this driver.

## Risks

The command path busy-waits with no timeout, so broken hardware or register programming can hang the CPU. EBU locking must stay paired across select/deselect or other EBU users can deadlock. The code assumes one chip and calls `BUG()` on other select indices. Register setup is hardware-specific, so incorrect resource bases or `lantiq,cs` values can silently direct commands to the wrong chip-select.

## Test/Build Signals

Build coverage requires the Lantiq raw NAND platform driver and raw NAND core to compile for a Lantiq-enabled kernel. Runtime signals are successful platform binding, `nand_scan()` identifying one chip, MTD registration, working partition discovery, and basic MTD read/write/erase tests without EBU wait-loop hangs.
