# Research: sources/linux/drivers/crypto/hisilicon/sec2/sec_crypto.h

## Purpose
This header defines the SEC2 crypto command and completion formats shared by the SEC crypto implementation. It provides the algorithm enums, addressing mode enums, completion status structure, and packed BD type 2 and BD type 3 submission entry layouts used to program the hardware.

## Important APIs/Data Structures
- `enum sec_calg`, `enum sec_hash_alg`, and `enum sec_cmode` encode the cipher, hash, and mode values written into hardware descriptors.
- `enum sec_ckey_type`, `enum sec_bd_type`, `enum sec_auth`, `enum sec_cipher_dir`, and `enum sec_addr_type` define the categorical fields consumed by `sec_crypto.c` while filling descriptors.
- `struct bd_status` is the compact software representation of completion state: tag, done bit, error type, flag, and ICV status.
- `struct sec_sqe_type2` and `struct sec_sqe` define the legacy/type-2 descriptor format, including key addresses, IV addresses, auth/cipher lengths, address pointers, and the combined `done_flag` completion field.
- `struct sec_sqe3` defines the newer BD type 3 format, including expanded packed bitfields, explicit 64-bit tag storage, split scene unions, and reused completion/diagnostic tail fields.
- The helper unions `bd3_auth_ivin`, `bd3_skip_data`, `bd3_stream_scene`, `bd3_no_scene`, `bd3_check_sum`, and `bd3_tls_type_back` model alternate field overlays within BD type 3.

## Control Flow
- There is no executable logic here; the control significance comes from how `sec_crypto.c` populates these structures. The descriptor fields are laid out so the runtime path can zero a `struct sec_sqe` or `struct sec_sqe3`, fill selected fields, submit it to hardware, then decode completion status from the returned memory image.
- The header also exposes `sec_register_to_crypto()` and `sec_unregister_from_crypto()`, which are the public registration entry points called from SEC core driver code.

## Dependencies
- Depends on Linux fixed-width and endianness types such as `__le16`, `__le32`, `__le64`, and `__packed`.
- Depends semantically on the SEC hardware programming model documented only implicitly through these field layouts and comments.
- Consumed directly by `sec_crypto.c`; its enums and struct offsets must remain aligned with hardware expectations and the bit shifts used in the implementation.

## Integration Points
- Upward integration is via function prototypes used by the SEC main driver to register or unregister algorithms.
- Sideways integration is with the queue submission/completion logic in `sec_crypto.c`, which serializes crypto request state into these descriptor types.
- The comments describing bit slices are part of the integration contract; they explain how numeric fields in the implementation map into packed descriptor words.

## Risks
- This file is highly layout-sensitive. Any field reordering, padding change, or type-width change would silently corrupt hardware programming.
- Comments encode bit allocations, but the compiler cannot validate those bitfield contracts. Callers must manually preserve consistency between shift constants in `sec_crypto.c` and the documented ranges here.
- Both BD type 2 and BD type 3 are present, so future cleanup that removes apparently unused fields can break version-dependent runtime logic.

## Test/Build Signals
- Build-time correctness depends on the header compiling with packed little-endian fields and matching all consumers.
- Runtime validation comes indirectly from SEC completion behavior: malformed descriptors surface as hardware error types, bad done flags, or AEAD ICV errors observed by `sec_crypto.c`.
- The presence of both registration prototypes is also a signal that this header is the public crypto-side interface for the SEC2 block.

