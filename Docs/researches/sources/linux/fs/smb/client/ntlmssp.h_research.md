# Research: sources/linux/fs/smb/client/ntlmssp.h

## Purpose
This header defines NTLMSSP protocol constants, wire-format structures, AV pair identifiers, and builder/parser function prototypes used for CIFS/SMB NTLM authentication negotiation, challenge decoding, and authenticate message construction.

## Important APIs and Data Structures
- `NTLMSSP_SIGNATURE` and message type constants identify negotiate, challenge, and authenticate messages.
- `NTLMSSP_NEGOTIATE_*` flags describe requested capabilities such as Unicode, signing, sealing, NTLM, target info, version, 128-bit/56-bit encryption, and key exchange.
- `enum av_field_type` lists target-info AV pair IDs, including NetBIOS names, DNS names, flags, timestamp, target name, and channel bindings.
- `SECURITY_BUFFER` describes NTLMSSP variable-length fields by length, maximum length, and buffer offset.
- `NEGOTIATE_MESSAGE`, `struct negotiate_message`, `CHALLENGE_MESSAGE`, and `AUTHENTICATE_MESSAGE` define packed on-wire messages.
- Prototypes declare `decode_ntlmssp_challenge()`, `build_ntlmssp_negotiate_blob()`, `build_ntlmssp_smb3_negotiate_blob()`, and `build_ntlmssp_auth_blob()`.

## Control Flow
The header has no executable control flow, but it defines the layout used by authentication code. Negotiation builders emit a message with signature, type, flags, security buffers, optional version, and trailing strings. Challenge decoding consumes the server challenge and target info. Auth blob construction sends the client responses, names, optional session key, flags, and version.

## Dependencies
The header depends on CIFS crypto key sizing, little-endian integer types, packed struct layout, NLS conversion in implementation files, and session/server structures passed into the prototypes.

## Integration Points
Session setup code includes this header to build SPNEGO/NTLMSSP security blobs for SMB1 and SMB2/SMB3 authentication. The SMB3 negotiate variant includes version negotiation behavior that differs from older blobs. Challenge decoding populates `struct cifs_ses` state later used for session keys, signing, and encryption.

## Risks
- Wire structures are packed and offset-based; padding or layout changes would break authentication.
- Negotiate flags are security-sensitive because they control signing, sealing, extended security, key exchange, and encryption strength.
- Security buffer offsets must be validated by implementation code to avoid out-of-bounds parsing of untrusted challenge blobs.
- NTLM authentication code handles password-derived secrets and session keys, so callers must preserve sensitive-memory cleanup discipline.

## Test and Build Signals
- Build should verify packed structure definitions and prototypes match implementation files.
- Runtime tests should cover SMB1 NTLMSSP, SMB2/SMB3 NTLMSSP, Unicode/OEM name handling, challenge target-info parsing, negotiate flag combinations, signing/encryption session key derivation, and malformed challenge blob rejection.
