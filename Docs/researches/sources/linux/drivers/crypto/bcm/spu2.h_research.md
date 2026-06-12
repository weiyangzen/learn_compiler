# Research: sources/linux/drivers/crypto/bcm/spu2.h

## Purpose
`spu2.h` defines the SPU2-specific wire format and public helper surface used by `spu2.c`. It complements the hardware-agnostic `spu.h` with SPU2 enum encodings, fixed metadata bitfields, payload limits, and function prototypes.

## Important APIs/data structures
- SPU2-specific enums:
  - `enum spu2_cipher_type`
  - `enum spu2_cipher_mode`
  - `enum spu2_hash_type`
  - `enum spu2_hash_mode`
  - `enum spu2_ret_md_opts`
- `struct SPU2_FMD` describes the fixed metadata block as four little-endian 64-bit control words.
- Macros define every ctrl0-ctrl3 bitfield, such as `SPU2_CIPH_TYPE`, `SPU2_HASH_MODE`, `SPU2_RETURN_MD`, `SPU2_AAD2_OFFSET`, and `SPU2_PL_LEN`.
- Public prototypes expose the SPU2 backend service layer, including request creation, cipher-request init/finish, status decode, CCM IV update, and sizing helpers.

## Control flow
This header mostly defines layout rather than executing logic, but it strongly shapes how `spu2.c` assembles requests. Control flow in the implementation is organized around filling `struct SPU2_FMD` ctrl words using the masks and shifts defined here, then appending OMD key/IV bytes whose lengths are also encoded through these macros.

The one practical policy encoded in this header is that SPU2 response metadata handling and payload sizing are represented through ctrl bits rather than separate descriptor structures, which is why the implementation’s request path is centered on `spu2_fmd_ctrl{0,1,2,3}_write()`.

## Dependencies
- Relies on generic crypto sizing constants like `MAX_KEY_SIZE`, `MAX_IV_SIZE`, and the generic enums from `spu.h`, which the implementation includes before this header.
- Uses kernel bit and endian types such as `__le64`.

## Integration points
- Included by `spu2.c` to format and parse SPU2 request headers.
- Referenced conceptually by higher Broadcom crypto layers through the function prototypes, though those layers typically stay at the `spu.h` abstraction boundary.
- Coexists with `spum.h` as the alternate hardware-specific message-definition header.

## Risks
- The header encodes many 64-bit field masks as large integer literals. Type-width mistakes or accidental truncation in users would be dangerous.
- Several comments describe protocol semantics such as IV placement, returned metadata variants, and payload offset interpretation; if implementation and comments diverge, debugging would be difficult because the structures still compile.
- `SPU2_MAX_PAYLOAD` is derived from `SPU2_PL_LEN`, but implementation notes say hardware often ignores payload length except in CCM, so callers must not overgeneralize this constant.

## Test/build signals
- Successful compilation of `spu2.c` against these macros is only a weak signal because field-mask errors remain possible.
- The narrow, explicit prototype list helps reviewers see the intended public SPU2 API surface.
- Debug helpers declared here imply runtime header inspection is the main practical validation mechanism.
