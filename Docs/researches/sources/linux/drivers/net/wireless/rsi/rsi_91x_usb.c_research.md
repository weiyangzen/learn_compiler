# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_usb.c

## Purpose
`rsi_91x_usb.c` is the USB transport driver for RSI 91x devices. It registers the USB driver, probes/removes devices, discovers endpoints, implements USB register and packet transfers, manages RX URBs and RX thread setup, loads firmware, resets hardware, and supplies host-interface operations to the common HAL/core.

## Important APIs/data structures
- Module parameter `dev_oper_mode` selects the common operating mode.
- `rsi_driver` is the `struct usb_driver` with probe, disconnect, suspend, resume, and ID table.
- `rsi_dev_table` matches RSI 9113 and 9116 USB product IDs.
- `usb_host_intf_ops` supplies common/HAL callbacks for packet write, register read/write multiple, master register read/write, and firmware data block writes.
- USB transfer helpers include `rsi_usb_card_write()`, `rsi_write_multiple()`, `rsi_usb_reg_read()`, `rsi_usb_reg_write()`, `rsi_usb_read_register_multiple()`, and `rsi_usb_write_register_multiple()`.
- RX URB helpers include `rsi_rx_urb_submit()`, `rsi_rx_done_handler()`, `rsi_rx_urb_kill()`, and `rsi_usb_init_rx()`.
- Lifecycle helpers include `rsi_find_bulk_in_and_out_endpoints()`, `rsi_init_usb_interface()`, `rsi_deinit_usb_interface()`, `rsi_reset_card()`, `usb_ulp_read_write()`, `rsi_probe()`, and `rsi_disconnect()`.

## Control flow
USB probe calls `rsi_91x_init()`, initializes USB-private state, discovers bulk IN/OUT endpoints, allocates TX buffer and RX URBs, starts the USB RX thread, sets block size and host-interface callbacks, identifies device model from product ID, checks firmware status, and calls `rsi_hal_device_init()` if firmware must be loaded. It then submits WLAN RX URB and, when coexistence is active, BT RX URB.

TX packets from the common core reach `rsi_usb_host_intf_write_pkt()`. It extracts the firmware queue number from the packet descriptor and selects WLAN or BT endpoint. `rsi_write_multiple()` serializes through `dev->tx_buffer`; `rsi_usb_card_write()` adds USB TX headroom and sends a vendor/bulk-style transfer through the selected endpoint.

RX is URB-driven. `rsi_rx_urb_submit()` allocates an SKB, prepares an RX bulk URB for the endpoint, and submits it. `rsi_rx_done_handler()` validates URB status and length, queues the received SKB on `dev->rx_q`, wakes the USB RX thread, and immediately resubmits another URB. The thread itself is in `rsi_91x_usb_ops.c` and calls common `rsi_read_pkt()` for each queued SKB.

Register access is implemented with USB vendor control messages. Single master register reads/writes wrap `rsi_usb_reg_read()` and `rsi_usb_reg_write()`, while multiple access functions chunk larger transfers through `RSI_USB_BUF_SIZE`. Firmware loading uses `rsi_usb_load_data_master_write()` to write blocks into device memory.

Disconnect stops rfkill/mac80211, detaches Bluetooth when needed, kills BT/WLAN URBs, resets the card, kills the USB RX thread and frees URBs/TX buffer, then calls common deinit. Suspend/resume callbacks are present but minimal in this file.

## Dependencies
- Linux USB APIs for endpoint descriptors, URBs, bulk pipes, control messages, interface data, and module USB driver registration.
- Common RSI allocation/deinit, RX dispatch, mac80211 detach/rfkill, and HAL firmware initialization.
- USB-specific structures and constants from `rsi_usb.h`.
- Firmware reset and watchdog constants from `rsi_hal.h`.
- Optional coexistence/BT detach paths from `rsi_coex.h` and related exported BT ops.

## Integration points
- Hardware discovery entry point for USB RSI devices.
- Installs `adapter->host_intf_ops = &usb_host_intf_ops` so HAL and common TX do not need USB-specific code.
- RX URB completion queues packets to the USB RX thread, which converges into common `rsi_read_pkt()`.
- Probe and disconnect coordinate with mac80211 attach/detach through the management initialization path and explicit teardown calls.

## Risks
- `dev->tx_buffer` is reused for writes; callers rely on common bus serialization to avoid concurrent corruption.
- URB completion resubmits from callback context and must use `GFP_ATOMIC`; allocation or submission failures can stop RX until recovery.
- RX queue is bounded by `RSI_MAX_RX_PKTS`; overflow drops packets and can cause firmware/host backpressure.
- Vendor register transfers chunk data and copy through temporary buffers; length or address mistakes can corrupt firmware loading/reset.
- Disconnect ordering is critical: URBs must be killed before freeing buffers and before common state disappears.
- Reset paths differ between 9113 and 9116 watchdog/control registers; wrong model detection can leave hardware in an inconsistent state.

## Test/build signals
- Build signals include valid USB ID table/module metadata and successful compilation against current USB URB/control-message APIs.
- Probe success signals: endpoints found, RX URBs allocated/submitted, firmware loaded or detected, host ops installed, and management FSM starts.
- Runtime signals: TX frames select WLAN/BT endpoints correctly, RX URB completion wakes the RX thread, register reads/writes succeed during firmware load and reset.
- Teardown signals: URBs killed, RX thread completed, queues purged, card reset, mac80211 detached, and no USB use-after-free warnings.
