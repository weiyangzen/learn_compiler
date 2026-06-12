# Research: sources/linux/arch/s390/crypto/aes_s390.c

## Purpose
This file implements the classic CPACF-backed AES drivers for s390. It registers accelerated skcipher algorithms for ECB, CBC, XTS, full-XTS, and CTR modes plus an AEAD implementation for GCM, while falling back to generic crypto transforms when the requested key or mode is not directly supported by the hardware path.

## Important APIs/Data Structures
Important local data structures are s390_aes_ctx, s390_xts_ctx, and gcm_sg_walk, along with the CPACF function masks km_functions, kmc_functions, kmctr_functions, and kma_functions. Publicly visible algorithm objects include ecb_aes_alg, cbc_aes_alg, xts_aes_alg, fullxts_aes_alg, ctr_aes_alg, and gcm_aes_aead. Key helper interfaces include the fallback setkey and request-routing helpers, per-mode setkey and encrypt/decrypt routines, and aes_s390_register_skcipher plus aes_s390_init/fini.

## Control Flow
Initialization probes available CPACF subfunctions, registers only the algorithms the hardware can accelerate, and allocates the shared ctrblk page only when CTR support is present. At request time, each mode-specific setkey checks whether the key and function code are hardware-usable; if not, the request is redirected to a fallback crypto transform. GCM combines KMA-based authenticated encryption with scatter-gather walking and mode-specific IV or tag handling.

## Dependencies
It depends on the kernel crypto API, scatterwalk helpers, AES and GHASH definitions, CPACF query and execution interfaces, module infrastructure, and fallback crypto transforms allocated through the generic framework.

## Integration Points
The Makefile builds it under CONFIG_CRYPTO_AES_S390, and module_cpu_feature_match ties activation to S390_CPU_FEATURE_MSA. Other crypto consumers see only the standard algorithm names such as ecb(aes), ctr(aes), xts(aes), and gcm(aes), so this file integrates at the generic crypto registration boundary rather than through arch-private callers.

## Risks
This is a large multi-mode driver with many fallback edges, so key-size handling and scatterlist corner cases are the major maintenance risks. Another risk is partial hardware support: the init path may register only some modes, and per-request paths still have to make correct fallback decisions when a mode exists but a specific key shape is unsupported.

## Test/Build Signals
Initialization logs and the presence of registered crypto algorithms are the main runtime signals. Build signals include successful CPACF feature probing and registration of only the expected subset of algorithms for the configured hardware capabilities.
