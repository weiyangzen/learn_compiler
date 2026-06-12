# Research: sources/linux/arch/x86/crypto/Makefile

## Purpose
This Makefile maps x86 crypto Kconfig symbols to the concrete object files that implement each accelerated algorithm and mode combination.

## Important APIs/Data Structures
- Relevant mappings in this subset:
  - `obj-$(CONFIG_CRYPTO_AEGIS128_AESNI_SSE2) += aegis128-aesni.o`
  - `aegis128-aesni-y := aegis128-aesni-asm.o aegis128-aesni-glue.o`
  - `obj-$(CONFIG_CRYPTO_AES_NI_INTEL) += aesni-intel.o`
  - `aesni-intel-$(CONFIG_64BIT) += aes-ctr-avx-x86_64.o aes-gcm-aesni-x86_64.o ...`
- The file also wires many other x86 crypto families (Twofish, Serpent, Camellia, Blowfish, CAST, SM4, ARIA).

## Control Flow
During Kbuild evaluation, enabled config symbols expand the corresponding `obj-*` assignments. Composite objects such as `aegis128-aesni.o` are formed from an assembly file plus a C glue layer. `aesni-intel.o` gains extra 64-bit-only object members, including the CTR and GCM assembly files in this task.

## Dependencies
- Consumes configuration symbols from `arch/x86/crypto/Kconfig`.
- Relies on consistent object naming between source filenames and Kbuild targets.
- Assumes architecture and compiler settings support the relevant assembly syntax and instruction sets.

## Integration Points
- This is the build bridge between config selection and the optimized crypto implementations.
- It ties `aegis128-aesni-glue.c` to `aegis128-aesni-asm.S`, and ties the AES CTR/GCM assembly objects into the broader `aesni-intel` implementation.

## Risks
- A wrong object list silently changes which implementations are linked, even if Kconfig still exposes the feature.
- Split implementations are especially sensitive: missing either the glue file or assembly file produces link failures or disabled acceleration.

## Test/Build Signals
- Primary signal is successful Kbuild linkage of the composite objects under the relevant config symbols.
- Functional signal is that the crypto API registers the expected driver names when these objects are built and loaded.
