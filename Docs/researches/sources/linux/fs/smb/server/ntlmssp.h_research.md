# Research: sources/linux/fs/smb/server/ntlmssp.h

## Purpose
Defines NTLMSSP constants, wire structures, AV pair identifiers, and per-session authentication scratch state used by ksmbd authentication.

## Important APIs/Data Structures
- NTLMSSP message constants: signature, message types, negotiate flags, crypto key sizes, and encrypted password sizes.
- `enum av_field_type`: target-info AV pair ids for names, flags, timestamp, restrictions, target name, and channel bindings.
- Packed wire structs: `security_buffer`, `target_info`, `negotiate_message`, `challenge_message`, `authenticate_message`, and `ntlmv2_resp`.
- `struct ntlmssp_auth`: session-level NTLMSSP state with client/server flags, challenge ciphertext, cryptkey, and session-key mode.

## Control Flow
This header contains no executable flow. Authentication code interprets negotiate, challenge, and authenticate blobs using these packed layouts and flags.

## Dependencies
- Linux fixed-width and endian-qualified integer types.
- Consumers are expected to perform little-endian conversions around packed fields.
- `user_session.h` depends on `CIFS_KEY_SIZE` for session key storage.

## Integration Points
- SMB2 session setup and authentication code parse and generate NTLMSSP security blobs using these definitions.
- Session state uses the CIFS key sizes declared here.
- Signing and encryption key derivation depends on authenticated session material produced from NTLMSSP exchange.

## Risks
- Packed wire layouts must match NTLMSSP exactly; field reordering or padding would break authentication.
- Security buffer offsets are untrusted client-controlled values and require bounds checking in consumers.
- Negotiate flags drive signing, sealing, Unicode/OEM interpretation, and key strength; incorrect flag handling can weaken authentication.

## Test/Build Signals
- Build catches missing constants but not wire-layout compatibility.
- Authentication tests with NTLMv2, signing, anonymous/invalid credentials, and malformed security buffers exercise these definitions.
- Interop tests with Windows and Linux SMB clients are important because this file encodes protocol layout.
