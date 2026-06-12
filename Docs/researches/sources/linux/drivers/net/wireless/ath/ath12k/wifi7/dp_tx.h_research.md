# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.h

## Purpose
This header declares Wi-Fi 7 TX datapath entry points for transmit, completion handling, and vdev bank configuration.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_tx()` submits a packet for a link vif with optional multicast global sequence number metadata.
- `ath12k_wifi7_dp_tx_completion_handler()` processes a TX completion ring.
- `ath12k_wifi7_dp_tx_get_vdev_bank_config()` returns HAL bank configuration bits for a link vif.
- The functions use `struct ath12k_pdev_dp`, `struct ath12k_link_vif`, `struct ath12k_dp`, `struct ath12k_base`, and `struct sk_buff`.

## Control Flow
The header has no runtime control flow.

## Dependencies
The header relies on common ath12k and Linux networking types being visible to including translation units. Implementations live in `dp_tx.c`.

## Integration Points
Common TX code and Wi-Fi 7 datapath service code include this header. `dp.c` installs `ath12k_wifi7_dp_tx_get_vdev_bank_config()` in the architecture ops table and calls the completion handler for TX ring masks.

## Risks
Callers must pass the correct pdev/link vif pairing, ring id, and multicast metadata. The header does not encode locking or lifetime requirements for skb, vif, or datapath objects.

## Test and Build Signals
Compile callers against the declared prototypes and run transmit/completion tests to validate ABI expectations between common datapath code and Wi-Fi 7-specific implementation.
