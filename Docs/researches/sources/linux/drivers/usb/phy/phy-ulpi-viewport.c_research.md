# Research: sources/linux/drivers/usb/phy/phy-ulpi-viewport.c

## Purpose

This file provides generic ULPI viewport access operations for controllers that expose a single MMIO viewport register instead of direct ULPI bus access. It exports `ulpi_viewport_access_ops` so PHY/controller drivers can perform ULPI register reads and writes through the legacy `usb_phy_io_ops` interface.

## Important APIs/Data Structures

The exported object is `struct usb_phy_io_ops ulpi_viewport_access_ops`, with `.read = ulpi_viewport_read` and `.write = ulpi_viewport_write`. The operations use `otg->io_priv` as the viewport MMIO address and encode ULPI command bits with `ULPI_VIEW_WAKEUP`, `ULPI_VIEW_RUN`, `ULPI_VIEW_WRITE`, `ULPI_VIEW_ADDR()`, and data extraction/insertion macros.

## Control Flow

Each read or write first writes a wakeup command to the viewport and waits for the wakeup bit to clear with `ulpi_viewport_wait()`. Reads then issue a run/read command for the requested register, wait for run completion, and return the data field from the viewport. Writes issue a run/write command with register and value and wait for completion.

## Dependencies

The file depends on MMIO `readl()`/`writel()`, atomic polling via `readl_poll_timeout_atomic()`, and the legacy USB PHY/OTG/ULPI definitions. It assumes callers have already mapped and stored the viewport pointer in `usb_phy->io_priv`.

## Integration Points

`phy-ulpi.c` can use these operations when creating a generic ULPI PHY, and `phy-tegra-usb.c` does exactly that for Tegra ULPI mode by setting `tegra_phy->ulpi->io_priv` to `regs + ULPI_VIEWPORT`.

## Risks

The wait helper is atomic and has a fixed two millisecond timeout; slow or wedged viewport hardware returns an error that propagates as a failed ULPI access. The code trusts `otg->io_priv`; a missing or incorrect MMIO pointer causes invalid register access. Register layout is generic only for controllers matching this viewport encoding.

## Test/Build Signals

Build coverage requires USB ULPI and MMIO helper definitions. Runtime validation is indirect: ULPI PHY initialization should read vendor/product IDs, pass the scratch-register integrity check, and complete register writes through these operations without timeout.
