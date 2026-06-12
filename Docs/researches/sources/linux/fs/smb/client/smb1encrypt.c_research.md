# Research: sources/linux/fs/smb/client/smb1encrypt.c

## Purpose
This file implements SMB1/CIFS packet signing and signature verification using the session key and MD5-based SMB1 signing algorithm.

## Important APIs/Data Structures
- `cifs_sign_rqst()` writes the SMB1 signature field and returns the expected response sequence number.
- `cifs_verify_signature()` recomputes and compares a response signature.
- `cifs_calc_signature()` is the local MD5 wrapper around the shared `__cifs_calc_signature()` helper.
- The code operates on `struct smb_rqst`, `struct TCP_Server_Info`, and `struct smb_hdr` signature fields.

## Control Flow
Signing first checks whether the SMB header requests security signatures and whether negotiation is still needed. Before session establishment it writes the special session-setup dummy signature. After establishment it stores the current sequence number in the SMB header, reserves the response sequence number, advances the server sequence by two, computes the MD5 signature over the request, and copies the first eight bytes into the header. Verification skips unsigned setup state and oplock-release locking packets, saves the server-provided signature, inserts the expected sequence number into the header, recomputes the signature under the server lock, and uses `crypto_memneq()` for comparison.

## Dependencies
The file depends on Linux MD5 helpers, FIPS state, crypto constant-time comparison utilities, and CIFS/SMB1 protocol structures. It relies on the server session key populated during session setup.

## Integration Points
`smb1proto.h` exports signing functions and `smb1ops.c` uses SMB1 transport callbacks that sign requests and verify responses. Session setup in `smb1session.c` and shared session establishment in `sess.c` populate the key material that this file consumes.

## Risks
MD5 is disallowed under FIPS, so signing returns `-EOPNOTSUPP` when `fips_enabled` is set. Sequence-number handling is delicate: request and response numbers must stay synchronized with transport retries, cancel requests, and session setup dummy signatures. Verification temporarily mutates the received header signature area to recompute the expected signature.

## Test/Build Signals
Build coverage requires the kernel MD5 API and SMB1 insecure legacy support. Runtime signals include successful signed SMB1 requests/responses, `-EACCES` on signature mismatch, and `-EOPNOTSUPP` in FIPS mode. Negative tests should cover NULL inputs, sequence mismatch, and oplock-release skip behavior.
