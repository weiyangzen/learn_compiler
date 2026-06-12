# Research: sources/linux/arch/mips/include/asm/octeon/crypto.h

## Purpose
This header provides inline assembly helpers for using Octeon's COP2 crypto/hash instructions from the kernel. It covers MD5, SHA1, SHA256, and SHA512 state/block loading and start operations, plus COP2 enable/disable hooks.

## Important APIs/data structures
- `OCTEON_CR_OPCODE_PRIORITY`: priority value likely used by opcode-emulation/exception ordering.
- `octeon_crypto_enable()` / `octeon_crypto_disable()`: manage access to COP2 crypto state.
- Hash state/block macros such as `write_octeon_64bit_hash_dword`, `read_octeon_64bit_hash_dword`, `write_octeon_64bit_block_dword`, `octeon_md5_start`, `octeon_sha1_start`, `octeon_sha256_start`.
- SHA512-specific forms `write_octeon_64bit_hash_sha512`, `read_octeon_64bit_hash_sha512`, `write_octeon_64bit_block_sha512`, `octeon_sha512_start`.

## Control flow
1. Callers enable crypto COP2 access and preserve prior state with `octeon_crypto_enable()`.
2. They load hash state and message block words via the provided COP2 move macros.
3. They trigger the selected algorithm by writing the final start word to the special COP2 register.
4. They read back digest state if needed and disable COP2 access with `octeon_crypto_disable()`.

## Dependencies
- Includes `<linux/sched.h>` and `<asm/mipsregs.h>`.
- Depends on `struct octeon_cop2_state`, endian helpers like `cpu_to_be64`, and a kernel built for Octeon COP2 support.

## Integration points
- Used by Octeon-optimized crypto routines in the MIPS port.
- Ties into COP2 context management so crypto instructions can be used safely in kernel code.

## Risks
- The header visibly contains duplicated SHA1/SHA256/SHA512 macro blocks, which is harmless to preprocessing only because the redefinitions are identical, but it is a maintenance smell.
- These macros are architecture- and privilege-specific; misuse outside properly enabled COP2 sections will fault.
- Endianness handling differs between MD5/SHA1/SHA256 helpers and SHA512 helpers, so callers must follow the intended data format exactly.

## Test/build signals
- Build signal is successful assembly of the COP2 instruction macros on Octeon-capable toolchains.
- Runtime signals include correct digest computation using the hardware accelerator and stable COP2 state save/restore behavior.
