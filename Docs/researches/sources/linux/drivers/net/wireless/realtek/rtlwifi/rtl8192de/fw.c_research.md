# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.c

## Purpose
This file implements PCI RTL8192DE firmware download coordination and reserved-page packet upload for firmware power-save support.

## Important APIs/Data Structures
Public functions are `rtl92d_download_fw` and `rtl92d_set_fw_rsvdpagepkt`. Static `_rtl92d_cmd_send_packet` sends a command SKB through the beacon queue. The file contains a 768-byte `reserved_page_packet` template with beacon, PS-Poll, null data, and probe-response pages and defines page indexes such as `BEACON_PG`, `PSPOLL_PG`, `NULL_PG`, and `PROBERSP_PG`.

## Control Flow
Firmware download extracts firmware version fields, skips a 32-byte header when present, uses a global firmware-download lock and register bit `0x1f[5]` to coordinate dual-MAC download, waits if another MAC is downloading, resets 8051 RAM firmware if needed, enables firmware download, writes the image, disables download, polls readiness, clears the in-process bit, and runs firmware init polling. Reserved-page flow patches MAC/BSSID/AID fields into the static packet template, allocates an SKB, sends it through the beacon queue command descriptor path, and sends an H2C reserved-page-location command on success.

## Dependencies
It depends on rtlwifi base/PCI/EFUSE headers, RTL8192D register/definition/firmware common headers, and PCI-specific `fw.h`/`sw.h`. It uses global firmware mutexes, TX ring structures, SKB allocation, descriptor fill operations, and H2C helpers from `fw_common.c`.

## Integration Points
`rtl92de_hw_init` calls `rtl92d_download_fw`. `rtl92de_set_hw_reg` calls `rtl92d_set_fw_rsvdpagepkt` during join-BSS reporting so firmware knows reserved-page locations for power-save frames. The command packet is injected through the PCI beacon TX ring.

## Risks
Firmware coordination depends on global locks and a magic in-process register bit; incorrect handling can deadlock or double-download in dual-MAC mode. The reserved-page template is static and mutated in place, so concurrent callers could race. `_rtl92d_cmd_send_packet` assumes beacon queue descriptor index 0 and dequeues/frees an existing SKB. Firmware header size assumptions must match the firmware blob.

## Test/Build Signals
Build validates firmware common macros and TX ring types. Runtime signals are successful firmware version logging, no firmware readiness errors, successful join-BSS H2C reports, and working firmware low-power behavior using beacon/PS-Poll/null reserved pages.
