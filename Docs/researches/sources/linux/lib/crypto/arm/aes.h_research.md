# Research: sources/linux/lib/crypto/arm/aes.h

## Purpose
This ARM-specific AES header plugs the ARM scalar assembly block cipher into the generic AES library. It supplies arch prepare, encrypt, and decrypt functions expected by `aes.c`.

## Important APIs/data structures
The header declares `__aes_arm_encrypt()` and `__aes_arm_decrypt()` assembly entry points. It defines `aes_preparekey_arch()`, `aes_encrypt_arch()`, and `aes_decrypt_arch()`, operating on `union aes_enckey_arch`, `union aes_invkey_arch`, `struct aes_enckey`, and `struct aes_key`.

## Control flow
Key preparation delegates to `aes_expandkey_generic()`, because the ARM transform uses the standard expanded key arrays. Encryption and decryption check whether unaligned access is inefficient and whether input or output lacks 4-byte alignment. If so, they copy through a 4-byte-aligned stack bounce buffer; otherwise, they call the assembly routine directly.

## Dependencies
The header depends on definitions from `<crypto/aes.h>` and helper functions in `aes.c`, including `aes_expandkey_generic()`. It also depends on `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, `IS_ALIGNED()`, and the ARM assembly object.

## Integration points
`aes.c` includes this as `"aes.h"` when the build adds `-I$(src)/$(SRCARCH)` and `CONFIG_CRYPTO_LIB_AES_ARCH` is enabled for ARM.

## Risks
The stack bounce buffer must be exactly block-sized and aligned. The wrapper assumes assembly routines can operate in-place on the bounce buffer. If architecture unaligned-access policy changes, this path must still protect ARM instructions that require alignment.

## Test/build signals
Build success requires `arm/aes-cipher-core.o`. Tests should cover AES encryption/decryption with aligned buffers, deliberately unaligned `in` or `out`, in-place operation, and all AES key lengths.
