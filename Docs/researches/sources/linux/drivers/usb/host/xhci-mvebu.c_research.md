# Research: sources/linux/drivers/usb/host/xhci-mvebu.c

## Purpose

`xhci-mvebu.c` implements a Marvell MVEBU platform quirk that configures USB3 controller MBus windows so the controller can access DRAM chip-select regions.

## Important APIs/Data Structures

- `xhci_mvebu_mbus_init_quirk()` is the public quirk entry point called by platform xHCI setup.
- `xhci_mvebu_mbus_config()` clears and programs up to `USB3_MAX_WINDOWS` address windows.
- `struct mbus_dram_target_info` and `struct mbus_dram_window` come from the MVEBU MBus subsystem and describe DRAM target ID, chip-select base, size, and attributes.
- `USB3_WIN_CTRL(w)` and `USB3_WIN_BASE(w)` compute per-window register offsets.

## Control Flow

The quirk locates the second MMIO resource from the platform device, temporarily maps it with `ioremap()`, obtains DRAM window information through `mv_mbus_dram_info()`, clears all four USB3 windows, writes one controller window per DRAM chip select, and unmaps the resource. The mapping exists only during probe-time configuration.

## Dependencies

The file depends on Linux IO, platform resource, OF/platform device, USB HCD, and MVEBU MBus APIs. It includes `xhci-mvebu.h` for its exported declaration and `xhci.h` for HCD context.

## Integration Points

`xhci-plat.c` installs `xhci_mvebu_mbus_init_quirk` in `xhci_plat_priv` for Armada 375/380 compatible strings. The generic platform probe invokes it through the `init_quirk` callback before running `xhci_gen_setup()`.

## Risks

The code assumes resource index 1 is the MBus window register block and that `dram->num_cs` does not exceed the hardware window count. It manually maps and unmaps the resource, so early returns must keep the mapping balanced. Incorrect MBus attributes or base/size truncation to 64 KiB boundaries would break DMA visibility.

## Test/Build Signals

Build requires `CONFIG_USB_XHCI_MVEBU` and MBus support. Runtime evidence is successful probe on Armada platforms and working DMA to devices without transfer faults after the MBus windows are programmed.
