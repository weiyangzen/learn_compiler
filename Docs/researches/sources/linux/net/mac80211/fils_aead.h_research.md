# Research: sources/linux/net/mac80211/fils_aead.h

## Purpose

`fils_aead.h` is the small internal interface for FILS association frame authenticated encryption. It exposes the request encryption and response decryption helpers implemented in `fils_aead.c` to the rest of mac80211 managed association code.

## Important APIs/Data Structures

- `fils_encrypt_assoc_req(struct sk_buff *skb, struct ieee80211_mgd_assoc_data *assoc_data)` encrypts a FILS association request SKB in place.
- `fils_decrypt_assoc_resp(struct ieee80211_sub_if_data *sdata, u8 *frame, size_t *frame_len, struct ieee80211_mgd_assoc_data *assoc_data)` decrypts and authenticates a received FILS association response buffer in place.
- The declarations depend on `struct sk_buff`, `struct ieee80211_sub_if_data`, and `struct ieee80211_mgd_assoc_data`, which are supplied through surrounding mac80211/kernel include context rather than directly included here.

## Control Flow

This header has no executable control flow. It only provides an include guard and two function declarations. Callers include it when they need to invoke FILS AEAD processing as part of association request construction or association response parsing.

## Dependencies

- Depends conceptually on `ieee80211_i.h` for `struct ieee80211_sub_if_data` and `struct ieee80211_mgd_assoc_data`.
- Depends on Linux networking SKB declarations for `struct sk_buff`.
- The implementation behind these declarations depends on AES-SIV helper logic and cfg80211 element parsing in `fils_aead.c`.

## Integration Points

- Included by `fils_aead.c` to validate declarations against definitions.
- Intended for managed MLME association paths that own `ieee80211_mgd_assoc_data` and raw association frame buffers.
- Keeps FILS AEAD details out of broader headers such as `ieee80211_i.h`, limiting the visible API to two operations.

## Risks

- Because this header does not include prerequisite type definitions, it relies on include ordering or prior forward declarations in users.
- The prototypes expose mutable buffers and in-place frame length adjustment; callers must pass writable SKB/frame storage and valid FILS association state.
- Any signature change must be coordinated with both association call sites and `fils_aead.c`.

## Test/Build Signals

- Build failures will identify missing type visibility or mismatched declarations/definitions.
- There is no standalone runtime behavior to test for this header; coverage comes from FILS association encryption/decryption tests that include and call the declared APIs.
