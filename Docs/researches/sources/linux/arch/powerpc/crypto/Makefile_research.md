# Research: sources/linux/arch/powerpc/crypto/Makefile

## Purpose
Kbuild manifest that selects PowerPC crypto objects, generated assembly, and module composition. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API. As a Kbuild manifest, it decides which generated or object files participate in the final image.

## Important APIs/Data Structures
The key build declarations are `obj-$(CONFIG_CRYPTO_AES_PPC_SPE) -> aes-ppc-spe.o`, `obj-$(CONFIG_CRYPTO_AES_GCM_P10) -> aes-gcm-p10-crypto.o`, `obj-$(CONFIG_CRYPTO_DEV_VMX_ENCRYPT) -> vmx-crypto.o`, `aes-ppc-spe-y -> aes-spe-glue.o`, `aes-gcm-p10-crypto-y -> aes-gcm-p10-glue.o aes-gcm-p10.o ghashp10-ppc.o aesp10-ppc.o`, `vmx-crypto-objs -> vmx.o aes_cbc.o aes_ctr.o aes_xts.o`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_CRYPTO_AES_PPC_SPE) -> aes-ppc-spe.o`, `obj-$(CONFIG_CRYPTO_AES_GCM_P10) -> aes-gcm-p10-crypto.o`, `obj-$(CONFIG_CRYPTO_DEV_VMX_ENCRYPT) -> vmx-crypto.o`, `aes-ppc-spe-y -> aes-spe-glue.o`, `aes-gcm-p10-crypto-y -> aes-gcm-p10-glue.o aes-gcm-p10.o ghashp10-ppc.o aesp10-ppc.o` top to bottom, expands the selected object lists or generated-source rules, and then folds those results into the PowerPC sub-build when the matching configuration is enabled.

## Dependencies
Configuration gating visible in the file includes `CONFIG_CRYPTO_AES_PPC_SPE`, `CONFIG_CRYPTO_AES_GCM_P10`, `CONFIG_CRYPTO_DEV_VMX_ENCRYPT`, `CONFIG_CPU_LITTLE_ENDIAN`, `CONFIG_PPC64_ELF_ABI_V2`. Its downstream dependencies are the object or generated files named in those rules.

## Integration Points
The declarations here connect Kconfig selections to the actual PowerPC crypto objects, generated assembly, and module names that register algorithms at runtime.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes. Even though the file may be declarative, a mismatch in constants, section layout, or build gating can break consumers far away from the declaration point.

## Test/Build Signals
The primary build signal is whether Kbuild expands and compiles `obj-$(CONFIG_CRYPTO_AES_PPC_SPE) -> aes-ppc-spe.o`, `obj-$(CONFIG_CRYPTO_AES_GCM_P10) -> aes-gcm-p10-crypto.o`, `obj-$(CONFIG_CRYPTO_DEV_VMX_ENCRYPT) -> vmx-crypto.o`, `aes-ppc-spe-y -> aes-spe-glue.o`, `aes-gcm-p10-crypto-y -> aes-gcm-p10-glue.o aes-gcm-p10.o ghashp10-ppc.o aesp10-ppc.o` into the expected built-in objects or modules. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation.
