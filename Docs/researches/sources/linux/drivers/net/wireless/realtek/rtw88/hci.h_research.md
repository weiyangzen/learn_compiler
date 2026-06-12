# Research: sources/linux/drivers/net/wireless/realtek/rtw88/hci.h

## Purpose
`hci.h` defines the host-controller abstraction used by rtw88 bus implementations. It provides a uniform operation table for PCI, USB, and SDIO transport behavior plus inline helpers for TX, power-save, firmware transfer, reserved/H2C data writes, register access, RF access, masked register operations, and queue flushing.

## Important APIs/Data Structures
- `struct rtw_hci_ops` contains bus-specific callbacks for TX write/kick, queue flush, setup/start/stop, deep/link power-save, interface configuration, dynamic RX aggregation, firmware page writes, reserved-page/H2C data writes, and 8/16/32-bit register access.
- Inline wrappers include `rtw_hci_tx_write()`, `rtw_hci_setup()`, `rtw_hci_start()`, `rtw_hci_stop()`, `rtw_hci_deep_ps()`, `rtw_hci_link_ps()`, `rtw_hci_interface_cfg()`, `rtw_hci_write_firmware_page()`, `rtw_hci_write_data_rsvd_page()`, and `rtw_hci_write_data_h2c()`.
- Register helpers include `rtw_read8/16/32()`, `rtw_write8/16/32()`, set/clear helpers, masked read/write helpers, and `rtw_hci_type()`.
- RF helpers `rtw_read_rf()` and `rtw_write_rf()` call chip ops and assert `rtwdev->mutex` is held.

## Control Flow
Most functions are thin dispatchers through `rtwdev->hci.ops`. Optional callbacks such as `dynamic_rx_agg` and `flush_queues` are null-checked. Masked writes perform read-modify-write using `__ffs(mask)` to align caller data into the requested field, and 32-bit masked writes warn on unaligned addresses.

## Dependencies
The header assumes the driver core provides `struct rtw_dev`, `struct rtw_tx_pkt_info`, HCI type enum, RF path enum, chip ops, and hardware queue counts. It is used by `efuse.c`, `fw.c`, `mac.c`, and `mac80211.c` through register, firmware, and queue helpers.

## Integration Points
`mac.c` uses HCI type and firmware page write paths during power-on, firmware download, FIFO setup, and queue flushing. `fw.c` uses HCI data paths for H2C packets and reserved-page downloads. `mac80211.c` uses HCI queue flushing during key changes, flush callbacks, and scan start. `efuse.c` uses register access helpers for physical efuse reads.

## Risks
Because the wrappers mostly dereference function pointers without validation, every bus implementation must fully populate required callbacks before use. Mask arguments must be nonzero for `__ffs(mask)`. RF access is mutex-constrained; misuse will trigger lockdep and can race hardware state. Queue flushing is best-effort when bus ops omit `flush_queues`.

## Test/Build Signals
Build signals are consistent callback signatures for all bus implementations and no missing required ops. Runtime signals include successful register reads/writes across bus types, firmware/reserved-page writes completing, queue flushes honoring `drop`, and no lockdep warnings on RF access.
