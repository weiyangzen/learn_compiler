# Research: sources/linux/net/mac80211/wep.h

## Purpose

`wep.h` declares the internal mac80211 WEP crypto interface shared by WEP implementation code and TX/RX paths that need legacy WEP handling.

## Important APIs and Data Structures

- Declares `ieee80211_wep_init()` for IV/context initialization.
- Declares raw data helpers `ieee80211_wep_encrypt_data()` and `ieee80211_wep_decrypt_data()` using `struct arc4_ctx`, RC4 key bytes, and payload buffers.
- Declares frame-level `ieee80211_wep_encrypt()` for full SKB WEP encapsulation.
- Declares TX/RX crypto handlers `ieee80211_crypto_wep_encrypt()` and `ieee80211_crypto_wep_decrypt()`.
- Important dependent structures are `struct ieee80211_local`, `struct sk_buff`, `struct ieee80211_rx_data`, `struct ieee80211_tx_data`, and key definitions from `key.h`.

## Control Flow

The header has no executable flow, but it defines the call boundary: local setup initializes WEP state, management/TX paths may call frame encryption directly, and generic crypto handlers are invoked by mac80211 transmit and receive pipelines.

## Dependencies

It includes skbuff and integer type definitions plus internal `ieee80211_i.h` and `key.h`. Those dependencies expose mac80211 local state, TX/RX handler result enums, and key material needed by the implementation.

## Integration Points

`wep.c` provides these declarations. `util.c` uses direct WEP encryption for shared-key authentication, while TX/RX handler code can use the declared crypto handlers when WEP keys are active.

## Risks

Because the header exposes raw buffer helpers as well as SKB handlers, callers must pass correct data lengths and include or exclude IV/ICV exactly as documented in the implementation. The header also ties users to internal mac80211 structures, so it is not a stable external API.

## Test and Build Signals

Build signals include consistent prototypes with `wep.c` and successful inclusion by mac80211 files that need WEP. Runtime validation belongs to the implementation: successful WEP encrypt/decrypt round trips, expected TX/RX handler return codes, and correct behavior for hardware crypto flag combinations.
