# Research: sources/linux/net/mac80211/tkip.h

## Purpose
This header declares the internal TKIP encrypt/decrypt entry points used by mac80211 and defines the receive-side decrypt status codes. It is the compact interface for code that needs TKIP payload processing without exposing the implementation details from `tkip.c`.

## Important APIs/Data Structures
The header declares `ieee80211_tkip_encrypt_data(struct arc4_ctx *ctx, struct ieee80211_key *key, struct sk_buff *skb, u8 *payload, size_t payload_len)` and `ieee80211_tkip_decrypt_data(struct arc4_ctx *ctx, struct ieee80211_key *key, u8 *payload, size_t payload_len, u8 *ta, u8 *ra, int only_iv, int queue, u32 *out_iv32, u16 *out_iv16)`.

It defines the decrypt result enum: `TKIP_DECRYPT_OK`, `TKIP_DECRYPT_NO_EXT_IV`, `TKIP_DECRYPT_INVALID_KEYIDX`, and `TKIP_DECRYPT_REPLAY`. The signatures depend on `struct arc4_ctx`, `struct ieee80211_key`, and `struct sk_buff`.

## Control Flow
The header has no executable control flow. It establishes the compile-time contract that callers use to enter TKIP encryption or decryption. The decrypt return enum gives callers a branchable result model for success, malformed/non-extended IV, wrong key index, and replay rejection.

## Dependencies
It includes `<linux/types.h>`, `<linux/crypto.h>`, and local `key.h`. Those provide fixed-width integer types, ARC4 context declaration, and mac80211 key structures required by the function prototypes.

## Integration Points
Callers integrate through these prototypes when preparing encrypted TKIP transmit payloads or validating/decrypting received TKIP payloads. Because `ieee80211_tkip_decrypt_data()` returns the candidate IV counters by pointer, callers are expected to coordinate decrypt success with later MIC validation and replay-state update.

## Risks
The API exposes raw payload pointers, payload lengths, queue indices, and address pointers, so callers must supply correctly parsed frame data. The `only_iv` flag changes behavior substantially by validating IV/replay state without normal decryption. Enum values are negative except success, so code that treats any nonzero value generically must preserve enough detail for diagnostics.

## Test/Build Signals
Build signal is successful inclusion from TKIP users with complete definitions of `struct ieee80211_key` and compatible crypto/skb declarations. Runtime signals come from the implementation returning the documented enum values and from callers handling `out_iv32`/`out_iv16` only on successful decryption.
