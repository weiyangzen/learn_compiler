# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/usb.c

## Purpose
`usb.c` is the common rtlwifi USB bus layer. It provides synchronous vendor register I/O, endpoint discovery, USB TX/RX queue and URB management, mac80211 probe/disconnect glue, adapter start/stop hooks, RX delivery, TX submission/completion, and common USB interface operations used by USB Realtek chip drivers.

## Important APIs/data structures
- Exported lifecycle entry points:
  - `rtl_usb_probe()`
  - `rtl_usb_disconnect()`
- Interface ops:
  - `rtl_usb_start()`
  - `rtl_usb_stop()`
  - `rtl_usb_tx()`
  - `rtl_usb_tx_chk_waitq_insert()`
  - `rtl_usb_ops`
- Register I/O:
  - `_usbctrl_vendorreq_sync()`
  - `_usb_read*_sync()`
  - `_usb_write*_sync()`
  - `_usb_write_chunk_sync()`
  - `_rtl_usb_io_handler_init()`
- RX path:
  - `_rtl_usb_init_rx()`
  - `_rtl_prep_rx_urb()`
  - `_rtl_rx_completed()`
  - `_rtl_rx_work()`
  - `_rtl_usb_rx_process_noagg()`
  - `_rtl_usb_rx_process_agg()`
  - `_rtl_usb_receive()`
- TX path:
  - `_rtl_usb_init_tx()`
  - `_rtl_usb_tx_preprocess()`
  - `_rtl_usb_transmit()`
  - `_rtl_usb_tx_urb_setup()`
  - `_rtl_submit_tx_urb()`
  - `_rtl_tx_complete()`
  - `_usb_tx_post()`
  - `_rtl_usb_cleanup_tx()`
- State comes from `struct rtl_usb`, `struct rtl_usb_priv`, `struct rtl_priv`, USB anchors, SKB queues, tasklets, and mac80211 `ieee80211_hw`.

## Control flow
- Probe allocates `ieee80211_hw` with rtlwifi USB private data, allocates the shared USB control buffer array, initializes locks/work items/completions, stores USB interface/device pointers, sets rtlwifi config and interface ops, installs USB I/O handlers, reads chip/eeprom info, initializes endpoints/TX/RX, initializes common software/mac80211 state, initializes chip software variables and LEDs, registers hardware, and marks interface start.
- Endpoint initialization scans current USB altsetting descriptors, records bulk IN/OUT endpoints, calls chip-specific endpoint mapping and mac80211-queue mapping hooks, then initializes TX anchors/SKB queues and RX anchors/tasklet/queue.
- Adapter start calls chip `hw_init()`, initializes RX config, sets USB and HAL start state, then submits a pool of RX URBs.
- RX completion validates packet size and queue depth, allocates a new skb with alignment/radiotap reserve, copies URB data, queues the skb, schedules the RX tasklet, and resubmits the URB. Disconnect/shutdown statuses stop resubmission and queue the URB for deferred coherent-buffer cleanup.
- RX tasklet processes queued skbs unless USB is stopped. Non-aggregated RX parses the descriptor through chip `query_rx_desc`, strips descriptor/driver-info bytes, updates stats/LED/beacon state, runs action processing, and passes good frames to mac80211.
- TX maps a mac80211 queue to a USB hardware queue, applies PM/action/statistics preprocessing, asks the chip to fill the TX descriptor, creates a bulk OUT URB, submits it, and reports completion through `ieee80211_tx_status_irqsafe()`.
- Stop/deinit paths set HAL/USB stop state, cancel work, kill RX/TX anchors, purge queues, free deferred RX coherent buffers, call chip `hw_disable()`, and release software resources.

## Dependencies
- Linux USB core: control messages, URBs, anchors, coherent buffers, endpoint descriptors, interface data.
- mac80211: `ieee80211_alloc_hw`, registration, RX/TX status, SKB control blocks, queues.
- Common rtlwifi core/base/power-save code, including `rtl_init_core()`, `rtl_deinit_core()`, `rtl_init_rx_config()`, deferred work callbacks, action processing, beacon statistics, and LED hooks.
- Chip-specific `rtl_hal_cfg` and `usb_interface_cfg` callbacks for endpoint mapping, RX/TX descriptor handling, aggregation, and firmware/H2C behavior.
- Firmware common address constants from `rtl8192c/fw_common.h` for vendor-request retry suppression during firmware download.

## Integration points
- USB chip modules call `rtl_usb_probe()` and `rtl_usb_disconnect()` from their USB driver probe/remove functions.
- `rtlpriv->io` function pointers route register access through USB vendor requests.
- `rtlpriv->intf_ops = &rtl_usb_ops` connects common rtlwifi/mac80211 operations to this bus layer.
- Chip HAL ops provide descriptor parsing/filling and hardware initialization while this file owns USB transport.

## Risks
- `_usbctrl_vendorreq_sync()` uses a static error counter shared across devices and logs only the first few failures.
- Control I/O shares a ring of `rtlpriv->usb_data` buffers protected only for index selection; vendor requests are synchronous but concurrent callers still rely on separate buffer slots.
- Aggregated RX path logs `"rx agg not supported"` after processing, so chip configs enabling segregation need careful validation.
- `_rtl_usb_tx_preprocess()` passes `pdesc = NULL` to chip `fill_tx_desc`; USB chip implementations must tolerate this convention by writing headers into the skb rather than dereferencing a PCI descriptor.
- `_rtl_tx_complete()` returns immediately if USB is stopped, which can leave completion cleanup/reporting to broader stop cleanup paths.
- Probe failure paths converge to `-ENODEV`, losing the original error code.
- Correct cleanup ordering is critical because tasklets, workqueues, URBs, coherent buffers, and mac80211 registration all have separate lifetimes.

## Test/build signals
- Exported symbols `rtl_usb_probe` and `rtl_usb_disconnect` must resolve for USB chip drivers.
- Probe logs include RX max size, URB count, endpoint count, and endpoint descriptor details.
- Runtime USB validation includes successful vendor register I/O, firmware loading by chip code, submitted RX URBs, RX frame delivery to mac80211, TX status callbacks, and clean disconnect without URB or skb leaks.
- Error signals include `"No output end points found"`, invalid endpoint mapping, `"Too short packet from bulk IN"`, RX queue full messages, failed URB submissions, and vendor request timeout logs.
