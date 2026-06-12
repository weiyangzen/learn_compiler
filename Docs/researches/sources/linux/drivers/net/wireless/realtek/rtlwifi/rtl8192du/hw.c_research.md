# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.c

## Purpose
`hw.c` implements RTL8192DU USB hardware bring-up, shutdown, hardware variable handling, network-type changes, beacon programming, queue/page setup, and chip-version reporting. It is the main USB hardware-control file in the listed RTL8192DU subset.

## Important APIs and Data Structures
Exported APIs include `rtl92du_get_hw_reg()`, `rtl92du_set_hw_reg()`, `rtl92du_hw_init()`, `rtl92du_card_disable()`, `rtl92du_enable_interrupt()`, `rtl92du_disable_interrupt()`, `rtl92du_set_network_type()`, `rtl92du_set_check_bssid()`, `rtl92du_set_beacon_related_registers()`, `rtl92du_set_beacon_interval()`, `rtl92du_update_interrupt_mask()`, `rtl92du_linked_set_reg()`, and `rtl92du_read_chip_version()`. Important state includes `struct rtl_usb`, endpoint counts and queue selection, beacon-control shadow `reg_bcn_ctrl_val`, `struct rtl_hal`, `struct rtl_phy`, `struct rtl_mac`, and `struct rtl_ps_ctl`.

## Control Flow
`rtl92du_hw_init()` is the main sequence. It locks hardware init, resets IQK results, initializes MAC power and coexistence state, initializes the LLT table, downloads firmware, loads MAC config, partitions reserved TX pages by endpoint layout, sets TX buffer boundaries, maps software queues to USB endpoint priority, programs packet buffer/page sizes, receive config, EDCA, retry, operation mode, beacon parameters, AMPDU limits, LED hardware control, TX DMA behavior, early mode, BB config, RF config, BB/RF band configuration, hardware security, calibration, PA bias, and DM initialization. It then configures TSF sync and final register tweaks.

`rtl92du_set_hw_reg()` handles selected hardware variables locally: EDCA/ACM control, RCR updates, firmware join-BSS reports, TSF correction, and keep-alive no-op, delegating unknown variables to shared RTL8192D code. Network-type changes update MSR bits, beacon transmission state, beacon subfunctions, BSSID filtering, and LEDs. Shutdown stops traffic, turns RF off, resets MAC/BB blocks, coordinates power-off, resets MCU and GPIO/LED state, and locks power controls.

## Dependencies
The file includes rtlwifi core, CAM, USB, shared RTL8192D register/definition/DM/FW/HW/PHY headers, and local PHY/DM/FW/HW/TRX headers. It depends on many local PHY functions not in this file, plus shared helpers for LLT writes, firmware commands, beacon stop/resume, CAM reset, security setup, and EEPROM-derived values.

## Integration Points
This file is exposed through the RTL8192DU ops table in the USB driver glue. `fw.c` supplies firmware download. `dm.c` supplies DM init. Local PHY/RF/table/TRX files supply MAC/BB/RF programming and descriptor behavior. mac80211 state enters through hardware variables, operation mode, link state, beacon interval, and TSF.

## Risks
The init sequence is highly order-dependent: LLT, firmware, queue pages, BB/RF tables, security, and calibration must occur in the expected order. USB endpoint count and queue selection affect reserved-page math and TXDMA queue mapping. Power-off has multiple reset paths and retry loops; mistakes can leave MCU, GPIO, or power-state bits inconsistent. Interrupt enable/disable and mask update are no-ops, so callers must understand that USB interrupt management is elsewhere or unnecessary.

## Test and Build Signals
Build signals include successful symbol resolution for shared RTL8192D and local RTL8192DU helpers. Runtime signals include successful `rtl92du_hw_init()` return, firmware readiness, working TX/RX over all endpoint configurations, correct AP/station/adhoc mode transitions, beacon interval programming, successful suspend or card-disable paths, and no LLT or MAC init failure messages.
