# Research: sources/linux/lib/crypto/powerpc/aes.h

## Purpose
`aes.h` supplies PowerPC architecture hooks for the generic AES library, selecting SPE support when `CONFIG_SPE` is enabled or POWER8 vector crypto support otherwise.

## Important APIs/Data Structures
- SPE path exports `ppc_expand_key_*`, `ppc_generate_decrypt_key`, and SPE mode symbols, and wraps single-block encryption/decryption with `spe_begin()`/`spe_end()`.
- Non-SPE path defines static key `have_vec_crypto` for POWER8 vector crypto.
- `aes_preparekey_arch()`, `aes_encrypt_arch()`, and `aes_decrypt_arch()` are architecture hook implementations.
- `rndkey_from_vsx()` converts VSX round-key format back to generic format when SIMD is unavailable.

## Control Flow
On SPE builds, key preparation expands SPE keys and optional decrypt keys, while block operations enable kernel SPE around assembly calls. On non-SPE builds, key preparation uses VSX when CPU features and context allow it, otherwise generic key expansion. Encrypt/decrypt similarly choose VSX, convert VSX keys for rare no-SIMD contexts, or call generic AES.

## Dependencies
- Includes PowerPC SIMD, switch, CPU feature, jump label, preemption, and uaccess headers.
- Depends on generic AES helpers and architecture assembly symbols declared elsewhere.

## Integration Points
Included by the generic AES implementation for PowerPC-specific acceleration and module init hook setup.

## Risks
SIMD/SPE use requires preemption and pagefault state management. Key format conversion is a correctness fallback for keys prepared under VSX but used where SIMD is unavailable.

## Test/Build Signals
Tests should cover generic fallback, VSX available/unavailable paths, SPE single-block AES vectors, decrypt-key generation, and contexts where `may_use_simd()` is false.
