# Research: sources/linux/arch/powerpc/crypto/vmx.c

## Purpose
Registers Power8 VMX/Vector Crypto accelerated AES skcipher algorithms with the Linux crypto subsystem. It is a small module wrapper around the implementation objects declared in `aesp8-ppc.h`.

## Important APIs/Data Structures
The only local APIs are `p8_init()` and `p8_exit()`. Important integration objects are `p8_aes_cbc_alg`, `p8_aes_ctr_alg`, `p8_aes_xts_alg`, `crypto_register_skcipher()`, `crypto_unregister_skcipher()`, and `module_cpu_feature_match(PPC_MODULE_FEATURE_VEC_CRYPTO, p8_init)`.

## Control Flow
`p8_init()` registers CBC, then CTR, then XTS, and unwinds in reverse order if any registration fails. `p8_exit()` always unregisters XTS, CTR, and CBC in reverse setup order; module loading is gated by the vector-crypto CPU feature match.

## Dependencies
Depends on the generic crypto API, PowerPC CPU feature tables, and the actual AES implementation declarations in `aesp8-ppc.h`. It is loadable only on systems exposing `PPC_MODULE_FEATURE_VEC_CRYPTO`.

## Integration Points
Integrates with the module loader, the crypto algorithm registry, and the PowerPC cpufeature matching infrastructure. Userspace-visible effects come indirectly through accelerated algorithm availability in the kernel crypto API.

## Risks
Failure-path ordering matters because partial registration must be unwound exactly once. Another risk is assuming the feature gate fully matches the instruction usage in the underlying AES implementation.

## Test/Build Signals
Build signals are successful module compilation and symbol resolution against the AES algorithm objects. Runtime signals are module autoload on supported CPUs and crypto self-tests for CBC/CTR/XTS registration and correctness.
