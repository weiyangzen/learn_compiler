# Research: sources/linux/drivers/net/wireless/realtek/rtl8xxxu/core.c

## Purpose

`core.c` is the central Linux USB/mac80211 driver body for the Realtek RTL8xxxU family. It owns module metadata, USB device matching, mac80211 operation registration, common register access helpers, firmware loading and download, EFUSE reading, common MAC/PHY/RF initialization, TX/RX URB lifecycles, beacon handling, security CAM programming, rate/RSSI reporting, watchdog work, and shared Bluetooth coexistence command handling. Chip-specific differences are routed through `struct rtl8xxxu_fileops` callbacks stored in `priv->fops`, while this file supplies the common sequencing and many generation-specific helper implementations.

The file supports a broad USB ID table for RTL8723AU/BU, RTL8188EU/FU, RTL8192CU/EU/FU, RTL8710BU, and related devices. It declares the required firmware names through `MODULE_FIRMWARE`, exposes module parameters for debug and RX DMA aggregation tuning, and registers the USB driver with `module_usb_driver(rtl8xxxu_driver)`.

## Important APIs and Data Structures

- USB and module entry points:
  - `rtl8xxxu_probe()` allocates `ieee80211_hw`, initializes `rtl8xxxu_priv`, parses USB endpoints, identifies the chip, reads/parses EFUSE, loads firmware, initializes hardware, configures wiphy/mac80211 capabilities, and registers the hardware.
  - `rtl8xxxu_disconnect()` unregisters mac80211, powers the device off, releases firmware and mutexes, optionally resets an attached USB device, and frees `ieee80211_hw`.
  - `dev_table[]` maps USB vendor/product IDs to chip-specific `rtl8xxxu_fileops` tables through `driver_info`.
  - `rtl8xxxu_driver` binds `.probe`, `.disconnect`, `.id_table`, disables dynamic IDs, and disables hub-initiated LPM.

- mac80211 operations:
  - `rtl8xxxu_ops` provides `.tx`, `.start`, `.stop`, `.add_interface`, `.remove_interface`, `.config`, `.conf_tx`, `.bss_info_changed`, `.start_ap`, `.configure_filter`, `.set_key`, `.ampdu_action`, `.sta_add`, `.sta_remove`, `.sta_statistics`, `.get_antenna`, `.set_tim`, and scan callbacks.
  - `rtl8xxxu_supported_band`, `rtl8xxxu_rates`, and `rtl8xxxu_channels_2g` advertise 2.4 GHz channels, legacy rates, and HT capability populated during probe.
  - `rtl8xxxu_iface_limit` and `rtl8xxxu_combinations` describe optional concurrent station/AP support when the chip `fops` permits it.

- Common private state and per-peer state:
  - `struct rtl8xxxu_priv` is not defined in this file, but `core.c` uses it as the main state container for USB device pointers, endpoint pipes, `fops`, firmware data, MAC address, chip attributes, EFUSE data, TX/RX URB anchors, locks, work items, VIF slots, CAM/MACID bitmaps, RSSI/rate state, CFO tracking, and Bluetooth coexistence state.
  - `struct rtl8xxxu_vif` driver-private VIF state stores the hardware port number and group-key CAM index.
  - `struct rtl8xxxu_sta_info` driver-private station state stores RSSI EWMA, RSSI level, and MACID.
  - `struct rtl8xxxu_tx_urb` and `struct rtl8xxxu_rx_urb` wrap USB URBs and list nodes used by the TX free list and RX pending list.

- Register and firmware APIs:
  - `rtl8xxxu_write8/16/32()`, `rtl8xxxu_write*_set()`, `rtl8xxxu_write*_clear()`, `rtl8xxxu_write32_mask()`, `rtl8xxxu_read_rfreg()`, `rtl8xxxu_write_rfreg()`, and `rtl8xxxu_write_rfreg_mask()` are the core bus/register helpers. They use USB control messages and explicit endian conversion.
  - `rtl8xxxu_gen1_h2c_cmd()` and `rtl8xxxu_gen2_h2c_cmd()` send host-to-controller mailbox commands to firmware.
  - `rtl8xxxu_load_firmware()`, `rtl8xxxu_download_firmware()`, and `rtl8xxxu_start_firmware()` request, validate, transfer, and start firmware.
  - `rtl8xxxu_read_efuse()` reconstructs the logical EFUSE map from compact EFUSE headers and writes it into `priv->efuse_wifi.raw`.

- PHY/RF and calibration helpers:
  - Large static register tables such as `rtl8723a_phy_1t_init_table`, `rtl8192cu_phy_2t_init_table`, `rtl8188ru_phy_1t_highpa_table`, `rtl8xxx_agc_standard_table`, and `rtl8xxx_agc_highpa_table` feed PHY/AGC initialization.
  - `rtl8xxxu_init_phy_regs()`, `rtl8xxxu_gen1_init_phy_bb()`, `rtl8xxxu_init_phy_bb()`, `rtl8xxxu_init_phy_rf()`, and `rtl8xxxu_init_rf_regs()` apply BB/RF init tables and path-specific setup.
  - IQ/LC calibration helpers include `rtl8xxxu_fill_iqk_matrix_a()`, `rtl8xxxu_fill_iqk_matrix_b()`, `rtl8xxxu_gen1_phy_iq_calibrate()`, `rtl8723a_phy_lc_calibrate()`, and register save/restore helpers.

- TX/RX descriptor handling:
  - `rtl8xxxu_fill_txdesc_v1()`, `rtl8xxxu_fill_txdesc_v2()`, and `rtl8xxxu_fill_txdesc_v3()` fill chip-generation-specific descriptors.
  - `rtl8xxxu_tx()` builds the TX descriptor, selects queue, applies security bits, starts BA sessions when useful, calculates descriptor checksum, and submits a bulk OUT URB.
  - `rtl8xxxu_parse_rxdesc16()` and `rtl8xxxu_parse_rxdesc24()` parse aggregated USB RX buffers, split/cloned SKBs, C2H reports, PHY stats, crypto status, bandwidth, rate metadata, RSSI, and deliver frames through `ieee80211_rx_irqsafe()`.

## Control Flow

Probe starts with `rtl8xxxu_probe()`. The function rejects nothing by default, but marks untested IDs with extra EFUSE debug output. It allocates `ieee80211_hw`, initializes locks, lists, work queues, and SKB queues, saves the `fops` pointer from the USB ID entry, then discovers bulk IN, interrupt IN, and bulk OUT endpoints in `rtl8xxxu_parse_usb()`. It calls chip-specific `identify_chip`, `read_efuse`, `parse_efuse`, and `load_firmware`, then runs the common `rtl8xxxu_init_device()` sequence before registering with mac80211.

Device initialization is a staged hardware bring-up. `rtl8xxxu_init_device()` checks whether MAC power is already enabled, powers on through `fops->power_on`, initializes queue page boundaries and queue priority, downloads firmware with retries on `-EAGAIN`, starts firmware, optionally initializes antenna selection, writes MAC init tables, initializes PHY BB/RF, configures TRX buffer/page behavior, LLT, USB quirks, TX reports, RCR/filter defaults, response rates, SIFS/retry/EDCA, beacon parameters, burst/aggregation/lifetime registers, CAM invalidation, default TX power, RF calibration, thermal meter, CFO tracking defaults, and reserved broadcast/multicast MACIDs.

`rtl8xxxu_start()` is the runtime open path from mac80211. It initializes USB anchors, enables RF, optionally submits an interrupt URB, allocates 64 TX URB wrappers into a free list, marks RX as active, allocates/submits 32 RX bulk URBs, starts the rate/CFO watchdog, enables RX filter maps, and adjusts initial gain. On allocation failure it frees TX resources and disables data/management RX maps.

TX flow enters `rtl8xxxu_tx()`. The function verifies SKB headroom and size, obtains a TX URB from the free list, chooses a Realtek queue from frame type and mac80211 queue mapping, prepends the TX descriptor, sets multicast/security/MACID/AMPDU/RTS/CTS/SGI/short-preamble context, delegates generation-specific descriptor fields to `priv->fops->fill_txdesc`, calculates checksum, submits the URB on the selected bulk OUT pipe, and frees the SKB on error. Completion reports ACK status to mac80211 and returns the URB to the free list; low/high watermarks stop and wake mac80211 queues.

RX flow starts from submitted RX URBs. `rtl8xxxu_rx_complete()` appends actual bytes to the SKB, invokes `fops->parse_rx_desc`, and queues a replacement RX URB via a work item when successful. `rtl8xxxu_parse_rxdesc16()` and `rtl8xxxu_parse_rxdesc24()` convert little-endian descriptors in place, compute packet offsets, clone SKBs for aggregated buffers, route firmware C2H reports to `c2hcmd_queue`, parse PHY stats through `fops->parse_phystats`, update RSSI EWMA for matching stations, set mac80211 RX status flags, and pass frames upward.

Interface and association state is handled through mac80211 callbacks. `rtl8xxxu_add_interface()` supports up to two VIF slots and station/AP modes, may switch hardware ports to keep AP on port 0, programs link type and MAC address, and stores per-VIF port state. `rtl8xxxu_bss_info_changed()` reacts to association, preamble, slot time, BSSID, basic rate, and beacon changes; association computes a rate mask from supported legacy/HT rates, updates the RA report, sends firmware rate mask and connect reports, and adjusts beacon/TSF registers. AP start sets BSSID, beacon interval, and a connect report.

Stop and disconnect paths are layered. `rtl8xxxu_stop()` pauses TX, disables RX filters, marks RX shutdown, kills anchored URBs, disables RF and USB interrupts, cancels C2H/watchdog/beacon work, and frees RX/TX resources. `rtl8xxxu_disconnect()` unregisters mac80211, powers the chip off, clears interface data, frees firmware, destroys mutexes, optionally resets the still-attached USB device, and frees `ieee80211_hw`.

## Dependencies

- Linux kernel USB APIs: `usb_control_msg`, endpoint descriptors, bulk/interrupt pipe helpers, URB allocation/fill/submit/anchor/kill/free, `usb_driver`, `usb_device_id`, and USB interface driver data.
- Linux mac80211/cfg80211 APIs: `ieee80211_alloc_hw`, `ieee80211_register_hw`, `ieee80211_ops`, `ieee80211_rx_irqsafe`, `ieee80211_tx_status_irqsafe`, interface/station iteration, BA session APIs, beacon APIs, wiphy flags, channel definitions, RX/TX status structures, and key configuration.
- Linux kernel infrastructure: firmware loader, debugfs, LED classdev, workqueues, delayed work, mutexes, spinlocks, SKBs, list APIs, bitmaps, endian helpers, EWMA RSSI helpers, and module parameter/metadata macros.
- Local driver headers: `regs.h` supplies the register addresses and bit masks used throughout; `rtl8xxxu.h` supplies the private structures, firmware header, descriptor formats, fops contract, EFUSE constants, C2H/H2C layouts, RF path enums, and chip IDs referenced by this file.
- Chip-specific implementations: this file calls many `priv->fops` hooks, including `identify_chip`, `read_efuse`, `parse_efuse`, `load_firmware`, `power_on`, `power_off`, `reset_8051`, `init_phy_bb`, `init_phy_rf`, `config_channel`, `set_tx_power`, `fill_txdesc`, `parse_rx_desc`, `parse_phystats`, `cck_rssi`, `usb_quirks`, `llt_init`, `enable_rf`, `disable_rf`, `update_rate_mask`, `report_connect`, `report_rssi`, calibration hooks, LED brightness, and optional feature setup.

## Integration Points

- Kernel module integration is through `MODULE_*` metadata, `module_param_named()`, `MODULE_DEVICE_TABLE(usb, dev_table)`, and `module_usb_driver()`.
- Firmware integration is explicit: the module announces all firmware file names and loads the chip-selected name through `request_firmware()`. Firmware signatures are validated before download, and firmware readiness is polled through MCU download registers.
- mac80211 integration is the primary networking boundary. The registered `rtl8xxxu_ops` table lets mac80211 drive lifecycle, TX, channel changes, interface changes, BSS changes, AP beacons, encryption keys, AMPDU state, station add/remove, scan state, antenna reporting, and station statistics.
- USB integration maps endpoint descriptors into `priv->pipe_in`, `priv->pipe_interrupt`, and `priv->pipe_out[]` and uses bulk URBs for frame traffic. Optional interrupt URBs enable CPWM-style USB interrupt handling.
- Hardware security integration uses the Realtek CAM via `rtl8xxxu_cam_write()` and `rtl8xxxu_set_key()`, supporting WEP, TKIP, and CCMP offload with mac80211 flags for IV/MMIC/management-frame handling.
- Debug and observability integration includes debug masks, `dev_dbg`/`dev_info`/`dev_warn`/`dev_err`, debugfs EFUSE dump file, optional action-frame dumps, and rate/firmware/chip logging.
- LED integration registers a per-device LED only when the selected `fops` provides a brightness callback.
- Bluetooth coexistence and firmware event integration is via C2H command parsing for RTL8723B-style reports and RTL8188E TX reports, processed asynchronously from `c2hcmd_work`.

## Risks

- The file combines many chip generations in a single implementation, and behavior often branches on `priv->rtl_chip` or optional `fops` fields. Small changes can regress only one adapter family or USB ID.
- Register sequences are timing-sensitive and include many undocumented or vendor-derived values, explicit microsecond/millisecond delays, and comments noting uncertainty. Reordering or removing writes can break hardware bring-up, calibration, beaconing, or RF behavior.
- USB lifetime management is delicate. TX uses a free-list plus queue stop/wake watermarks; RX uses anchored URBs, cloned SKBs for aggregation, a pending list, and a shutdown flag. Error paths must not leak URBs/SKBs or resubmit after stop.
- RX descriptor parsing mutates descriptor memory from little-endian to CPU-endian in place, then pulls/trims SKBs based on descriptor-provided lengths. Bad descriptor validation or offset math can cause malformed SKBs, leaks, or out-of-bounds access.
- Firmware and H2C/C2H interactions depend on mailbox readiness, firmware signatures, checksum/ready polling, chip-specific register addresses, and mailbox widths. Timeout handling returns `-EAGAIN`/`-EBUSY`, but some callers retry only selected stages.
- Security CAM handling assumes low cipher selector bits match hardware cipher IDs and uses limited key indexes/CAM slots. AP group-key handling overloads descriptor IDs with `rtlvif->hw_key_idx`.
- Concurrent VIF support is constrained by two hardware ports and one channel. `rtl8xxxu_switch_ports()` contains a comment documenting assumptions about `vifs[0]` being NULL for current callers, making it risky to reuse without revisiting null handling.
- Global module parameters (`rtl8xxxu_debug`, DMA aggregation settings) affect all devices and can alter RX buffer aggregation and logging behavior at runtime.
- Build coverage alone is insufficient because much of the file is hardware behavior. USB IDs marked "untested" or behind `CONFIG_RTL8XXXU_UNTESTED` represent additional compatibility risk.

## Test and Build Signals

- Compile-time signals:
  - This file should build as part of the kernel driver that includes `regs.h` and `rtl8xxxu.h` and provides all chip-specific `rtl8xxxu_fileops` objects referenced in `dev_table[]`.
  - `MODULE_FIRMWARE` names must match installable firmware blobs for runtime operation, even though compilation does not validate their presence.
  - `CONFIG_RTL8XXXU_UNTESTED` changes the USB ID table by including many additional devices.

- Probe/runtime success signals:
  - Probe logs chip information via `rtl8xxxu_print_chipinfo()`.
  - Firmware load logs `rtl8xxxu: Loading firmware ...` and firmware revision/signature.
  - Successful probe reaches `ieee80211_register_hw()` and creates the optional LED plus debugfs `rtl8xxxu/efuse` file.
  - The start path submits RX/TX URBs and schedules the watchdog without returning an error.

- Failure signals visible in logs:
  - USB endpoint parsing can report too many IN, OUT, or interrupt pipes.
  - Probe can fail with "Fatal - failed to identify chip", "Fatal - failed to read EFuse", "Fatal - failed to parse EFuse", or "Fatal - failed to load firmware".
  - Firmware paths warn on `request_firmware()` failure, invalid signature, checksum poll timeout, and failure to start.
  - Hardware init may warn on MAC, PHY, RF, LLT, or queue priority failures.
  - TX may warn about insufficient SKB headroom, oversize SKBs, or inability to allocate a TX URB.
  - Beacon update can log failure to observe the beacon-valid bit.

- Functional validation targets:
  - USB probe/unplug cycles should not leak URBs/SKBs and should tolerate stop before disconnect.
  - Association should program BSSID, basic rates, rate masks, connect reports, RSSI watchdog updates, and CFO tracking without firmware mailbox busy errors.
  - TX/RX should be exercised with normal data, management frames, multicast/broadcast, encrypted traffic, AMPDU start/stop, and aggregated RX buffers.
  - AP mode should validate port switching, beacon update work, TIM changes, group key descriptor handling, and station MACID allocation/release.
  - Devices using each descriptor generation (`v1`, `v2`, `v3`) and RX descriptor size (`16`, `24`) need hardware-backed testing because shared code delegates critical format differences through `fops`.
