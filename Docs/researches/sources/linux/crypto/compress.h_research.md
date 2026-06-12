# Research: sources/linux/crypto/compress.h

## Purpose
Defines local internal declarations for compression-related Crypto API plumbing used elsewhere in the crypto subsystem.

## Important APIs/Data Structures
- Forward declarations for `struct acomp_req` and `struct comp_alg_common`.
- `crypto_init_scomp_ops_async(struct crypto_tfm *tfm)`.
- `comp_prepare_alg(struct comp_alg_common *alg)`.

## Control Flow
This header has no executable logic. It exists to share internal function prototypes without exporting them as public UAPI or external subsystem interfaces.

## Dependencies
- Includes local `internal.h`.
- Depends on concrete definitions of `acomp_req` and `comp_alg_common` in other source files.

## Integration Points
- Any local compression implementation that initializes synchronous-compression async ops or prepares algorithm metadata will include this header.

## Risks
- Because it is a purely internal header, prototype drift against implementations elsewhere would surface only at build time.
- Sparse documentation here means consumers must understand the hidden implementation contracts from the corresponding `.c` files.

## Test/Build Signals
- Header-only artifact; the build signal is successful compilation of translation units that include it.
- No standalone runtime or test behavior.
