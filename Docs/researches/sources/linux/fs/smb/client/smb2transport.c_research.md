# Research: sources/linux/fs/smb/client/smb2transport.c

## Purpose
`smb2transport.c` handles SMB2/SMB3 transport-adjacent mechanics: locating sessions/tree connections for incoming messages, deriving and retrieving signing/encryption keys, calculating/verifying SMB2/SMB3 signatures, allocating MID queue entries, assigning message ids, setting up synchronous/asynchronous requests, checking received responses, and allocating AEAD crypto transforms.

## Important APIs/Data Structures
- Key lookup and derivation functions include `smb3_get_sign_key`, `smb2_get_sign_key`, `generate_key`, `generate_smb30signingkey`, and `generate_smb311signingkey`.
- Session/tree lookup helpers include `smb2_find_smb_ses_unlocked`, `smb2_find_smb_sess_tcon_unlocked`, and exported `smb2_find_smb_tcon`.
- Signing helpers include `smb2_calc_signature`, `smb3_calc_signature`, `smb2_sign_rqst`, and exported `smb2_verify_signature`.
- MID lifecycle functions include `smb2_seq_num_into_buf`, `smb2_mid_entry_alloc`, `smb2_get_mid_entry`, `smb2_setup_request`, and `smb2_setup_async_request`.
- Receive and crypto allocation APIs include `smb2_check_receive` and `smb3_crypto_aead_allocate`.
- Internal `struct derivation`, `struct derivation_triplet`, HMAC-SHA256 contexts, AES-CMAC contexts, and `struct cifs_credits`/MID fields carry security and request-tracking state.

## Control Flow
Request setup assigns a new SMB2 message id based on credit charge, allocates a MID entry, inserts it into the server pending queue for synchronous requests, and signs the request when required. Async setup follows the same message-id and signing path but returns a MID without adding it to the pending list in this function.

Signing chooses HMAC-SHA256 for SMB2.0/2.1 and AES-CMAC for SMB3+. Both paths zero the header signature, optionally include an RFC1002 length prefix before signing the rest of the request, and copy the calculated first 16 bytes into the SMB header. Verification saves the server signature, zeros the header signature, recalculates, and compares with `crypto_memneq`.

SMB3 key generation builds signing, encryption, and decryption keys from session auth material with dialect-specific labels and contexts. Multichannel binding is special: a new channel receives only its own signing key, while the primary session keeps shared encryption/decryption keys.

Receive checking wraps the response in a one-vector `smb_rqst`, dumps a prefix for debugging, verifies signatures when enabled and not decrypted, then maps SMB2 status to Linux errno.

## Dependencies
- CIFS global/session/server data structures and locking from `cifsglob.h` and `cifsproto.h`.
- Protocol constants and function declarations from `smb2proto.h`, `smb2glob.h`, and `../common/smb2status.h`.
- Kernel crypto helpers for HMAC-SHA256, AES-CMAC, AEAD allocation, and constant-time signature comparison.
- CIFS debug and trace infrastructure.

## Integration Points
- `smb2pdu.c` relies on `smb2_setup_request`, `smb2_setup_async_request`, `smb2_check_receive`, key-generation hooks, and `smb3_crypto_aead_allocate`.
- The MID queue integrates with common CIFS send/receive code through `pending_mid_q`, callbacks, credits, and response demultiplexing.
- Multichannel code depends on channel signing keys stored in `ses->chans[]` and primary-server lookup for secondary channels.
- Dialect operation tables select `generate_smb30signingkey` or `generate_smb311signingkey`.

## Risks
- Signing correctness depends on exactly matching the wire bytes, including the optional RFC1002 length prefix. Any iov mutation before or after signing can invalidate signatures.
- Key lookup traverses shared session/channel lists under spinlocks. Missing references or wrong channel selection can produce use-after-free or incorrect signing keys.
- MID allocation and message-id rollback must stay paired on errors to avoid credit/message id gaps or stuck pending entries.
- Dummy signature handling during early session setup is intentionally special and must not leak into established signed traffic.
- AEAD allocation error unwinding must free partially allocated transforms to avoid crypto-resource leaks.

## Test/Build Signals
- Build with SMB2, SMB3, multichannel, and crypto configs enabled.
- Runtime tests should cover SMB2.1 HMAC signing, SMB3 AES-CMAC signing, SMB3.1.1 key derivation with preauth hash, AES-128/AES-256 CCM/GCM encryption allocation, multichannel binding, reconnect, and signature failure detection.
- Fault injection around MID allocation, key absence, crypto allocation, and send setup should return proper errno without leaving pending MID entries.
