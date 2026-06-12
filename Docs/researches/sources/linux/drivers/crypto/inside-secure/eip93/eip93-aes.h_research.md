# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-aes.h

## Purpose
- Declares the EIP93 AES skcipher algorithm templates so the platform driver can register them from a central list.
- Keeps AES-mode symbol exposure separate from the implementation file, which lets `eip93-main.c` depend only on declarations.

## Important APIs/Data Structures
- Exposes `extern struct eip93_alg_template` for `eip93_alg_ecb_aes`, `eip93_alg_cbc_aes`, `eip93_alg_ctr_aes`, and `eip93_alg_rfc3686_aes`.
- Introduces no new structures or helpers beyond those shared `eip93_alg_template` instances.

## Control Flow
- This header has no runtime control flow.
- Its declarations are consumed by `eip93-main.c`, which inserts these AES templates into the global `eip93_algs[]` list and later registers them if the hardware capability bits allow AES support.

## Dependencies
- Requires `struct eip93_alg_template` to be visible from previously included EIP93 core headers.
- Couples to `eip93-cipher.c`, which provides the actual template definitions and request methods.

## Integration Points
- Enables centralized algorithm inventory in `eip93-main.c` without circular inclusion of implementation units.
- Indirectly ties AES skcipher support to the generic cipher path in `eip93-common.c`, because each declared template eventually routes requests through that shared submission layer.

## Risks
- The header is intentionally minimal, so type availability depends on include order rather than self-contained includes.
- Any rename or removal of AES template symbols in `eip93-cipher.c` would break consumers here at link time.

## Test/Build Signals
- Successful compilation and linking of `eip93-main.c` against `eip93-cipher.c` is the main signal that these declarations stay in sync.
- Runtime visibility is through `crypto_register_skcipher()` succeeding for the AES templates when `EIP93_PE_OPTION_AES` is present.
