# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bt.h

## Purpose

`rtw8852bt.h` is the public chip header for RTL8852BT. It declares the number of RF and BB paths and exposes the `rtw8852bt_chip_info` object used by bus-specific modules.

## Important APIs and Data Structures

- `RF_PATH_NUM_8852BT`: defines two RF paths.
- `BB_PATH_NUM_8852BT`: defines two BB paths.
- `extern const struct rtw89_chip_info rtw8852bt_chip_info`: exported chip descriptor defined in `rtw8852bt.c`.

## Control Flow

This header has no runtime control flow. It acts as a compile-time contract: files that include it can size loops over two RF/BB paths and can reference the exported chip info.

## Dependencies

The direct dependency is `core.h`, which provides `struct rtw89_chip_info` and the common device types used by chip descriptors.

## Integration Points

- `rtw8852bt.c` defines the declared `rtw8852bt_chip_info`.
- `rtw8852bt_rfk.c` uses `RF_PATH_NUM_8852BT` for calibration loops and path-indexed tables.
- `rtw8852bte.c` includes this header to bind PCI device IDs to the RTL8852BT chip descriptor.

## Risks

- Path-count constants are used in array bounds and calibration loops. If the hardware path count changed, stale constants would cause missing calibration or out-of-bounds indexing.
- The header exposes only the chip descriptor, so any new chip-specific external entry point must be declared elsewhere or added here consistently.
- Build failures will occur if `rtw8852bt_chip_info` is not defined or not exported with a compatible type.

## Test and Build Signals

- A module build validates that consumers agree on the `rtw8852bt_chip_info` type and that the path constants compile in RFK code.
- Runtime sanity signals include both RF paths participating in RFK and TX/RX path configuration.
- PCI variant probing through `rtw8852bte.c` confirms the chip-info declaration is usable by bus binding code.
