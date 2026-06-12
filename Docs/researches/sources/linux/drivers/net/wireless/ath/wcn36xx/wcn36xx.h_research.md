# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/wcn36xx.h

## Purpose
`wcn36xx.h` is the central private header for the WCN36XX driver. It defines logging/debug masks, core hardware/channel macros, RF IDs, endian conversion helpers, and the private driver state structures attached to the hardware, virtual interfaces, and stations.

## Important APIs and Data Structures
- Debug mask bits and logging macros control categorized logging for DXE, SMD, RX, TX, HAL, MAC, beacon, PMC, and testmode paths.
- Channel/config macros extract current hardware channel, band, center frequency, listen interval, flags, and max power from mac80211 hardware state.
- RF IDs identify supported IRIS variants: unknown, WCN3620, WCN3660, and WCN3680.
- `buff_to_be()` converts an array of 32-bit words in place to big-endian representation.
- `struct wcn36xx_vif` stores per-interface firmware indexes, encryption type, BSS type, association state, power state, IPv6/GTK WoWLAN data, station list, and BMPS failure count.
- `struct wcn36xx_sta` stores per-station firmware indexes, DPU descriptor/signature data, encryption state, supported rates, and AMPDU state.
- `struct wcn36xx` stores global device state: mac80211 handle, firmware/NV metadata, rpmsg channel, QCOM shared-state bits, HAL buffers/completions/workqueue, scan state, DXE channels, locks, memory pools, TX ack tracking, A-MSDU queue, RF ID, debugfs data, supported bands/channels, and survey data.
- Inline converters map between mac80211 objects and driver-private `drv_priv` storage.

## Control Flow
- Driver initialization allocates and fills `struct wcn36xx`; later subsystems share it through `hw->priv`.
- Per-vif and per-station private structures are filled by mac80211 add/config callbacks and then updated by SMD response handlers.
- TX/RX and SMD code use inline converters to move between mac80211 objects and private state.
- `wcn36xx_is_fw_version()` gates firmware ABI choices in SMD paths.

## Dependencies
- Includes kernel completion, IPv6, printk, spinlock, and mac80211 APIs.
- Pulls in major WCN36XX internal headers: `hal.h`, `smd.h`, `txrx.h`, `dxe.h`, `pmc.h`, and `debug.h`.
- Depends on firmware ABI constants such as `WCN36XX_HAL_CAPS_SIZE` and `WCN36XX_HAL_VERSION_LENGTH`.

## Integration Points
- Nearly every WCN36XX source file uses this header for core state and debug helpers.
- `smd.c` updates firmware versions, feature caps, vif/sta indexes, scan state, and HAL queues.
- `txrx.c` consumes vif/sta TX indexes, A-MSDU queue, channel macros, survey data, and debug masks.
- Testmode reads firmware version fields from `struct wcn36xx`.

## Risks
- This header has broad coupling; changes to `struct wcn36xx`, `struct wcn36xx_vif`, or `struct wcn36xx_sta` can affect most driver paths.
- The `buff_to_be()` helper assumes length is a count of 32-bit words, not bytes; misuse would corrupt buffers.
- Inline `container_of()` conversions rely on mac80211 `drv_priv` layout and correct allocation sizes.
- Shared state spans IRQ, bottom-half, workqueue, and process contexts; lock annotations in structure comments are important.

## Test and Build Signals
- Build failures in many objects quickly reveal type or include-order regressions.
- Runtime signals include successful firmware bring-up, VIF/STA operations, TX/RX, scan, power management, and debug output.
- Config variation matters: IPv6 and debugfs sections compile conditionally and should be covered separately.
