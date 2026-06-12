# Research: sources/linux/drivers/usb/phy/phy-ulpi.c

## Purpose

This file implements generic legacy USB PHY support for ULPI transceivers. It identifies common ULPI devices, validates register access, programs OTG/function/interface-control flags, and provides a managed helper to allocate a `struct usb_phy` plus `struct usb_otg`.

## Important APIs/Data Structures

The main exported API is `devm_otg_ulpi_create()`, which allocates a managed `usb_phy` and `usb_otg`, initializes them through `otg_ulpi_init()`, and returns the PHY. `struct ulpi_info` and `ulpi_ids[]` provide informational vendor/product ID matching for known transceivers. `ulpi_set_host()` and `ulpi_set_vbus()` are installed as OTG callbacks.

## Control Flow

`ulpi_init()` reads four ULPI ID bytes, logs the vendor/product pair, recognizes known IDs when possible, performs a scratch-register integrity check, and then programs OTG, interface, and function-control registers from `phy->flags`. `ulpi_set_host()` records or clears the host bus and updates serial or carkit interface mode bits. `ulpi_set_vbus()` toggles internal or external VBUS drive bits based on flags.

## Dependencies

The code depends on `usb_phy_io_read()` and `usb_phy_io_write()` being backed by controller-specific I/O operations, such as the viewport ops in `phy-ulpi-viewport.c`. It also depends on legacy USB PHY/OTG structures, ULPI register definitions, devres allocation, and exported symbols for consumers.

## Integration Points

Controller-specific PHY drivers call `devm_otg_ulpi_create()` with their `usb_phy_io_ops` and desired ULPI flag mask, then set transport-specific fields such as `io_priv`. Tegra ULPI mode is one listed consumer. USB host controller setup can call the OTG `set_host` callback, and board/controller code can use `set_vbus`.

## Risks

The hardcoded ID table is informational only; unknown IDs are still accepted if scratch integrity passes. Incorrect flag combinations can program invalid line state, VBUS drive, serial mode, or opmode settings. All register operations depend on lower-level I/O ops; timeout or bus errors in those ops abort initialization. The helper returns `NULL` rather than an encoded error, so callers must handle allocation failure distinctly.

## Test/Build Signals

Build coverage requires legacy USB PHY, USB OTG, ULPI definitions, and export support. Runtime signals include logged ULPI vendor/product IDs, a passed scratch integrity check, successful writes to `ULPI_OTG_CTRL`, `ULPI_IFC_CTRL`, and `ULPI_FUNC_CTRL`, and correct host/VBUS behavior when OTG callbacks are invoked.
