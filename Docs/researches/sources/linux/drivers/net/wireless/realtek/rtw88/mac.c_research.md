# Research: sources/linux/drivers/net/wireless/realtek/rtw88/mac.c

## Purpose
`mac.c` handles low-level MAC setup for rtw88: channel register programming, power sequence parsing, power on/off, firmware download, TX/RX FIFO and queue layout, H2C queue initialization, queue flushing, driver-info receive configuration, and chip-specific MAC init/postinit delegation.

## Important APIs/Data Structures
- `rtw_set_channel_mac()` programs bandwidth, primary subchannel, MAC clock timing, and CCK check behavior.
- `rtw_pwr_seq_parser()` interprets chip power-sequence command arrays for PCI/USB/SDIO and cut-version masks.
- `rtw_mac_power_on()` and `rtw_mac_power_off()` wrap pre-system configuration, power sequence switching, and system configuration.
- `rtw_download_firmware()` chooses modern or legacy firmware download flow and resets H2C state after success.
- `rtw_write_firmware_page()` is the legacy firmware page writer exported to HCI code.
- `rtw_ddma_to_fw_fifo()` exposes DDMA transfer into firmware RX buffer.
- `rtw_mac_flush_queues()`, `rtw_set_trx_fifo_info()`, `rtw_mac_init()`, and `rtw_mac_postinit()` are the main runtime setup/flush APIs.

## Control Flow
Power-on first performs HCI/chip pre-configuration, then runs the chip power-on sequence. If the device is already powered, it power-cycles and retries. Successful power-on initializes system registers differently for legacy 8051 firmware CPUs versus newer WCPU designs.

Modern firmware download validates firmware section sizes, backs up registers, disables the WLAN CPU, resets the platform, sends firmware chunks through reserved-page TX buffer space, triggers IDDMA into firmware memory, validates checksums, restores registers, enables the CPU, validates firmware readiness, resets HCI descriptors, clears H2C sequence state, and sets `RTW_FLAG_FW_RUNNING`. Legacy download uses paged writes through `rtw_hci_write_firmware_page()` and legacy readiness bits.

MAC init maps software queues to DMA queues by HCI type/bulkout count, computes reserved/ac/public FIFO pages, programs priority queue page tables, initializes the H2C packet queue for newer chips, applies chip `mac_init`, enables PHY status in RX driver info, and lets HCI configure the bus interface.

## Dependencies
Within the listed subset, this file depends on `mac.h` for constants/prototypes, `fw.h` for firmware header sizes and reserved-page data writes, `debug.h` for diagnostics, and `hci.h` helpers for HCI type, setup, firmware-page writes, and register access. It also shares reserved FIFO layout with `fw.c`.

## Integration Points
`fw.c` relies on the FIFO addresses and H2C queue initialized here. `mac80211.c` calls MAC queue flushing via `rtw_mac_flush_queues()` and uses channel/MAC state through higher-level core paths. HCI bus implementations provide actual register and data transfer operations consumed by this file.

## Risks
Power sequencing is sensitive to HCI type, chip ID, and cut version; wrong masks can leave the device in an unusable power state. Firmware download touches many registers and must restore backed-up state on all successful paths; failure paths only partially unwind. FIFO page arithmetic must match chip tables or reserved pages and AC queues can overlap. Queue flushes poll for page availability and may time out under heavy traffic.

## Test/Build Signals
Build signals include exported symbols resolving and chip table structures matching queue/page access patterns. Runtime signals include successful power-on without `mac power on failed`, firmware readiness after download, `RTW_FLAG_FW_RUNNING` set, H2C queue size matching, FIFO reserved boundary validation passing, and queue flushes avoiding unexpected timeout logs.
