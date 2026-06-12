# Research: sources/linux/net/mac80211/fils_aead.c

## Purpose

`fils_aead.c` implements AES-SIV based authenticated encryption and decryption for FILS association and reassociation frames. It protects the variable portion of FILS association request/response frames after the FILS Session element while authenticating selected frame addresses, nonces, and unencrypted frame prefix fields as additional authenticated data.

## Important APIs/Data Structures

- `fils_encrypt_assoc_req()` encrypts the protected tail of a FILS association or reassociation request SKB in place and appends the AES-SIV synthetic IV.
- `fils_decrypt_assoc_resp()` decrypts and authenticates the protected tail of a FILS association response buffer in place and shrinks the frame length by `AES_BLOCK_SIZE`.
- `aes_siv_encrypt()` and `aes_siv_decrypt()` implement the file-local AES-SIV construction using S2V plus AES-CTR.
- `aes_s2v()` computes the RFC-style synthetic IV over AAD elements and plaintext.
- `gf_mulx()` doubles an AES block in GF(2^128), used by S2V.
- `struct ieee80211_mgd_assoc_data` supplies `fils_nonces`, `fils_kek`, and `fils_kek_len`.
- `struct ieee80211_mgmt`, `struct sk_buff`, and `struct element` model frame layout and parsed FILS Session elements.

## Control Flow

Encryption first determines whether the outgoing frame is association or reassociation to locate the Capability Information field and variable IEs. It searches the IEs for `WLAN_EID_EXT_FILS_SESSION`, validates the expected one-byte extension ID plus eight-byte session payload, and sets the encryption start immediately after that element. Five AAD vectors are then assembled: STA MAC address, AP BSSID, STA nonce, AP nonce, and the unencrypted frame range from Capability Information through the FILS Session element. The SKB is extended by one AES block, and `aes_siv_encrypt()` writes the IV followed by ciphertext at the original encrypted-tail position.

Decryption mirrors this layout for association responses. It validates the minimum frame length, finds the FILS Session element, checks that at least one AES block of IV is present, builds response-direction AAD vectors, decrypts with `aes_siv_decrypt()`, and compares the recomputed S2V value to the received synthetic IV. On success, the frame length is reduced by `AES_BLOCK_SIZE` to remove the IV overhead.

The AES-SIV helper splits the KEK into equal S2V and CTR keys. Encryption computes S2V over AAD plus plaintext, masks counter bits in the IV, and runs `ctr(aes)` over a temporary plaintext copy into the output buffer. Decryption runs CTR first into `out`, then recomputes S2V over the AAD plus decrypted plaintext and rejects mismatches with `-EINVAL`.

## Dependencies

- Includes Linux crypto headers for AES-CMAC, `skcipher`, scatterlists, and crypto utility XOR helpers.
- Uses `cfg80211_find_ext_elem()` to locate the FILS Session extended element.
- Uses mac80211 association state from `ieee80211_i.h`, especially `struct ieee80211_mgd_assoc_data`.
- Uses SKB mutation APIs (`skb_put`) and kernel allocation/freeing (`kmemdup`, `kfree`).
- Depends on the kernel crypto algorithm name `"ctr(aes)"`.

## Integration Points

- Public prototypes are declared in `fils_aead.h`.
- Managed association code supplies `assoc_data` containing FILS keys/nonces and calls these helpers around association request transmission and response handling.
- Debug/error logging for response failures uses `mlme_dbg()` with `struct ieee80211_sub_if_data`.
- Frame parsing is tightly coupled to `struct ieee80211_mgmt` association request/response layouts and FILS element placement.

## Risks

- `aes_siv_decrypt()` computes `crypt_len = iv_c_len - AES_BLOCK_SIZE`; callers must validate `iv_c_len >= AES_BLOCK_SIZE`, as `fils_decrypt_assoc_resp()` does.
- The AAD order differs between request and response; changing address or nonce ordering will break authentication compatibility.
- Encryption mutates the SKB in place and uses overlapping input/output around `encr`; the temporary plaintext copy in `aes_siv_encrypt()` is necessary to avoid CTR overwrite hazards.
- `addr[]` and `len[]` arrays must include one extra slot for plaintext/decrypted text; both public callers allocate `[5 + 1]`.
- Crypto allocation failures and key setup failures propagate directly; association code must tolerate transient `-ENOMEM` or crypto errors.

## Test/Build Signals

- Build coverage should catch crypto API and association data layout changes.
- Functional validation needs FILS association tests that verify both encrypted request generation and response decryption against a peer implementation.
- Negative tests should cover missing/short FILS Session elements, too-short encrypted response tails, wrong KEK/nonce values, and tampered ciphertext or AAD.
- Runtime failures are surfaced through return codes and MLME debug messages for association response decryption.
