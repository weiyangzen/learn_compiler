# Research: sources/linux/include/soc/fsl/dcp.h

## Purpose
Defines protected AES key slot handles for NXP MXS DCP (Data Co-Processor) crypto users. It provides symbolic one-byte key values passed to `crypto_skcipher_setkey()` for protected-key operation.

## Important APIs/Data Structures
The header defines `DCP_PAES_KEYSIZE` as 1 and key slot identifiers `DCP_PAES_KEY_SLOT0` through `DCP_PAES_KEY_SLOT3`, plus `DCP_PAES_KEY_UNIQUE` and `DCP_PAES_KEY_OTP`. There are no functions or structures.

## Control Flow
A DCP crypto user supplies one of the key-slot constants as the key material of size `DCP_PAES_KEYSIZE`, causing the DCP driver to use the corresponding protected hardware key slot rather than a normal software key buffer.

## Dependencies
No explicit dependencies. It is a shared constant header between DCP crypto driver and consumers.

## Integration Points
Integrates with the Linux crypto API through the DCP skcipher implementation. The constants represent driver-recognized protected AES handles rather than raw keys.

## Risks
Passing these constants to non-DCP crypto providers would be meaningless and insecure if treated as a one-byte raw key. Consumers must ensure the selected hardware slot is provisioned and that the DCP driver recognizes protected-key mode.

## Test/Build Signals
Build signals are DCP crypto users compiling. Runtime signals include `crypto_skcipher_setkey()` accepting the one-byte protected key handle on DCP, encryption/decryption using the expected slot, and rejection or fallback behavior on unsupported providers.
