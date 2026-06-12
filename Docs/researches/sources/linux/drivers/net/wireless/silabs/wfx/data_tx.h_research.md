# Research: sources/linux/drivers/net/wireless/silabs/wfx/data_tx.h

## Purpose
`data_tx.h` exposes WFX TX policy, SKB-private state, and mac80211 TX callback prototypes.

## Important APIs/Data Structures
`struct wfx_tx_policy` stores one firmware retry-policy entry. `struct wfx_tx_policy_cache` keeps used/free policy lists with a spinlock. `struct wfx_tx_priv` lives in mac80211 `rate_driver_data` and records transmit timestamp support data, ICV size, and VIF ID.

## Control Flow
The header supports TX policy initialization/upload, mac80211 TX and flush callbacks, TX confirmation dispatch, and helpers to recover WFX/HIF metadata from SKBs.

## Dependencies
It includes list and mac80211 headers plus HIF command/MIB API definitions.

## Integration Points
It is included by `wfx.h`, `data_tx.c`, `queue.c`, and other modules that inspect pending SKBs.

## Risks
`wfx_tx_priv` must fit into `ieee80211_tx_info.rate_driver_data`, enforced in `data_tx.c`. Policy-cache size and invalid index must remain aligned with firmware MIB constants.

## Test/Build Signals
Signals include compile-time size checks, successful retry-policy upload, and correct TX status reporting after confirmations.
