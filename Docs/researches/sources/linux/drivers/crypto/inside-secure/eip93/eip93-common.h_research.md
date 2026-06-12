# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-common.h

## Purpose
- Declares the shared EIP93 helper surface used across the algorithm frontend files and the platform driver.
- Separates common utility contracts from the heavier request/context definitions in `eip93-cipher.h`.

## Important APIs/Data Structures
- Declares descriptor ring accessors `eip93_get_descriptor()` and `eip93_put_descriptor()`.
- Declares `eip93_set_sa_record()` for encoding abstract algorithm flags into a hardware `struct sa_record`.
- Declares `eip93_parse_ctrl_stat_err()` to translate packet-engine status bits into Linux error codes.
- Declares `eip93_hmac_setkey()` for deriving ipad/opad state for HMAC-capable algorithms.
- Does not introduce local data structures; it references `struct eip93_device`, `struct eip93_descriptor`, and `struct sa_record` supplied elsewhere.

## Control Flow
- This header contributes no runtime flow, but it defines the compile-time interface used by `eip93-aead.c`, `eip93-cipher.c`, `eip93-hash.c`, and `eip93-main.c`.
- Request frontends call `eip93_set_sa_record()` and `eip93_hmac_setkey()` during setup; the driver core uses `eip93_parse_ctrl_stat_err()` when draining result descriptors.

## Dependencies
- Assumes consumers have already included headers that define the opaque structs mentioned in the prototypes.
- Couples directly to implementations in `eip93-common.c`.

## Integration Points
- Sits in the middle of the EIP93 stack: algorithm files call into it for shared SA/HMAC helpers, while the platform driver calls into it for descriptor/error handling.
- Keeps the common helper API narrow enough that the frontend files can avoid depending on the whole implementation body.

## Risks
- Like other EIP93 headers, it is not self-contained; missing prior includes for `struct eip93_device` or `struct sa_record` will break compilation in subtle include-order-dependent ways.
- The header only exposes a subset of the common request pipeline; callers still need `eip93-cipher.h` for submission helpers, which spreads the common contract across multiple headers.

## Test/Build Signals
- Build correctness is signaled by successful prototype matching between `eip93-common.c` and its consumers.
- Runtime signals are indirect because the header only exposes contracts; failures appear as broken request setup, wrong error mapping, or HMAC initialization problems elsewhere.
