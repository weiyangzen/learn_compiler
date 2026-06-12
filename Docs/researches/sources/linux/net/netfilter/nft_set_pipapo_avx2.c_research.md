# Research: sources/linux/net/netfilter/nft_set_pipapo_avx2.c

## Purpose
`nft_set_pipapo_avx2.c` provides an x86 AVX2-accelerated lookup implementation for the PIPAPO nftables set backend. It vectorizes lookup-table bucket intersections while preserving the same mapping-table and element semantics as the generic backend.

## Important APIs/Data Structures
The file uses PIPAPO structures from `nft_set_pipapo.h` and AVX2 declarations/alignment from `nft_set_pipapo_avx2.h`. Public functions are `nft_pipapo_avx2_estimate()`, `pipapo_get_avx2()`, and `nft_pipapo_avx2_lookup()`. Internal helpers include YMM load/AND/store macros, `nft_pipapo_avx2_refill()`, specialized lookup functions for common 4-bit and 8-bit field group counts, and `nft_pipapo_avx2_lookup_slow()` for uncommon layouts.

## Control Flow
The dataplane entry `nft_pipapo_avx2_lookup()` disables BH, verifies FPU usability, falls back to generic lookup when needed, dereferences the active match data, and calls `pipapo_get_avx2()`. `pipapo_get_avx2()` locks per-CPU scratch, begins kernel FPU use, prepares a zero register, then iterates fields. For each field it selects a specialized lookup routine based on group width and group count, producing either the next-field bitmap or a last-field rule index. On last-field matches, it checks expiry and generation state and continues to the next candidate if needed. It ends FPU use and releases scratch before returning.

## Dependencies
The file depends on x86_64 AVX2, kernel FPU APIs, inline assembly YMM operations, PIPAPO generic helpers, per-CPU scratch state, RCU active match data, and boot CPU feature detection.

## Integration Points
`nft_set_pipapo.c` exposes an AVX2 set type that uses this file's lookup and estimate functions when built for x86_64 outside UML. Generic `pipapo_get()` can also dispatch to `pipapo_get_avx2()` for control-plane lookups when AVX2 and FPU state are usable.

## Risks
Kernel FPU use is tightly constrained; callers must have BH disabled and `irq_fpu_usable()` must be true. Inline assembly correctness depends on register clobber assumptions and alignment. Specialized routines assume bucket sizes aligned to `NFT_PIPAPO_LONGS_PER_M256`. The local snapshot contains duplicated doc text and a duplicated assignment in one AVX2 path, which are build/review signals. Fallback must preserve semantics for unsupported group counts and unavailable FPU.

## Test/Build Signals
Build should cover x86_64 with AVX2, x86_64 without runtime AVX2, UML exclusion, and non-x86 builds where this file/header are inactive. Tests should compare AVX2 and generic lookup results for exact keys, ranges, expired elements, inactive generations, common group sizes for protocol/port/IPv4/MAC/IPv6 fields, uncommon slow-path field sizes, and FPU-unusable fallback.
