# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/wlan.h

## Purpose
This header defines the shared WILC WLAN hardware/software contract used by the SDIO, SPI, and bus-independent core code. It centralizes register addresses, packet header fields, VMM constants, interrupt masks, queue structures, HIF callback interfaces, config frame structures, chip identification helpers, and public WLAN core function prototypes.

## Important APIs/Data Structures
Major structures are `struct txq_entry_t`, `struct txq_fw_recv_queue_stat`, `struct txq_handle`, `struct rxq_entry_t`, `struct wilc_hif_func`, `struct tx_complete_data`, `struct wilc_cfg_cmd_hdr`, `struct wilc_cfg_frame`, and `struct wilc_cfg_rsp`. Macros define WILC1000/WILC3000 chip IDs, SDIO/SPI register offsets, interrupt clear/status bits, VMM table/header fields, buffer sizes, and packet offsets. Inline helpers `is_wilc1000()` and `is_wilc3000()` classify chip IDs.

## Control Flow
The header does not execute control flow itself, but its constants drive almost every runtime path. Bus drivers populate `wilc_hif_func`; `wlan.c` uses the HIF callbacks to wake the chip, download firmware, request VMM entries, transfer TX/RX blocks, and clear interrupts. Config frame structures define the byte layout used by `wlan_cfg.c` and `wilc_send_config_pkt()`.

## Dependencies
The header depends on Linux integer types and `bitfield.h`. It assumes surrounding declarations for `struct wilc`, `struct wilc_vif`, `struct net_device`, and `struct sk_buff` are provided by including translation units. Its exported prototypes depend on cfg80211/netdev-side functions implemented elsewhere in the WILC driver.

## Integration Points
This is the main ABI between WILC bus modules and the common WLAN core. SDIO and SPI implementations must satisfy every non-optional callback used by `wlan.c`. cfg80211/netdev code relies on public prototypes for initialization, TX enqueue, management TX, config WIDs, ISR handling, and chip/MAC discovery.

## Risks
Because this file encodes hardware register values and packed header fields, small macro mistakes can break both bus transports. Duplicate or misspelled macro names such as management flag spelling are part of the existing ABI and should not be casually renamed. The HIF table lacks explicit capability flags, so callers must know which callbacks can be NULL for a transport.

## Test/Build Signals
Build failures in any WILC bus or core file often indicate header contract drift. Runtime validation comes indirectly through successful register access, VMM TX/RX, interrupt handling, firmware boot, config command exchange, and correct chip detection for both WILC1000 and WILC3000.
