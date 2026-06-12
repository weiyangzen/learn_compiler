# Research: sources/linux/net/netfilter/nft_set_pipapo_avx2.h

## Purpose
`nft_set_pipapo_avx2.h` declares AVX2-specific PIPAPO interfaces and alignment requirements for x86_64 builds. It is a small bridge between the generic PIPAPO backend and the vectorized lookup implementation.

## Important APIs/Data Structures
When `CONFIG_X86_64` is enabled and UML is excluded, the header includes `asm/fpu/xstate.h`, defines `NFT_PIPAPO_ALIGN` from `XSAVE_YMM_SIZE`, forward-declares `struct nft_pipapo_match`, and declares `nft_pipapo_avx2_estimate()` and `pipapo_get_avx2()`.

## Control Flow
The header has no runtime control flow. Its main compile-time effect is defining `NFT_PIPAPO_ALIGN` before `nft_set_pipapo.h` is included so lookup tables and scratch maps can reserve alignment headroom for YMM loads.

## Dependencies
It depends on x86 FPU xstate definitions and PIPAPO generic type declarations supplied by including C files. It is configuration-gated to avoid exposing AVX2 symbols on unsupported architectures and UML.

## Integration Points
`nft_set_pipapo.c` and `nft_set_pipapo_avx2.c` include this header before the generic PIPAPO header so alignment macros are visible. The generic backend calls `pipapo_get_avx2()` only behind matching config and runtime CPU/FPU checks.

## Risks
The include guard is written as `#ifndef _NFT_SET_PIPAPO_AVX2_H` without a visible `#define _NFT_SET_PIPAPO_AVX2_H` in this snapshot, so repeated inclusion is not guarded. The header declares `pipapo_get_avx2()` but the listed source also references `nft_pipapo_avx2_lookup()` from another file without a declaration here, which can matter under stricter compiler settings.

## Test/Build Signals
Build should cover x86_64, UML, and non-x86 configurations. Header integration tests should ensure `NFT_PIPAPO_ALIGN` is set before generic alignment macros are evaluated and that AVX2 declarations are absent on unsupported targets.
