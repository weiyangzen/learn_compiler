# Research: sources/linux/lib/crypto/riscv/aes.h

## Purpose

`aes.h` provides the RISC-V AES architecture hook. It selects the `Zvkned` vector AES backend when the CPU and vector length support it, otherwise it uses the generic AES implementation.

## Important APIs and Data Structures

- Static key `have_zvkned` gates the accelerated path.
- Assembly APIs: `aes_encrypt_zvkned()` and `aes_decrypt_zvkned()`.
- Hook functions: `aes_preparekey_arch()`, `aes_encrypt_arch()`, `aes_decrypt_arch()`, and `aes_mod_init_arch()`.
- Key structures contain standard round keys and, when needed for fallback, inverse round keys.

## Control Flow

Key preparation always calls `aes_expandkey_generic()` so both generic and vector paths have suitable key material. Encrypt and decrypt check `have_zvkned` and `may_use_simd()`. If available, they enable kernel vector state, call the assembly backend, and disable vector state. Otherwise they call the generic AES encrypt/decrypt routines.

## Dependencies

The header depends on RISC-V SIMD/vector helpers, ISA extension detection, `riscv_vector_vlen()`, AES generic helpers, and the assembly file `aes-riscv64-zvkned.S`.

## Integration Points

It is included by the common AES library as the RISC-V override. It preserves the generic key schedule interface while adding runtime vector dispatch.

## Risks

The vector decrypt backend consumes standard round keys, while fallback decrypt consumes inverse round keys. Removing inverse-key preparation would break fallback. The static key requires both `ZVKNED` and VLEN >= 128; using it on narrower vector hardware would be invalid.

## Test and Build Signals

Build signals include successful RISC-V vector crypto compilation and symbol linkage. Runtime signals include AES self-tests for all key sizes with both vector and fallback paths, plus checks that vector use is skipped when `may_use_simd()` is false.
