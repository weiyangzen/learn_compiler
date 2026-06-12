# Research: sources/linux/net/xfrm/xfrm_algo.c

## Purpose
`xfrm_algo.c` is the XFRM algorithm descriptor registry. It maps IPsec/PF_KEY algorithm identifiers and names to kernel crypto API algorithm names, key limits, IV sizes, authentication truncation sizes, compression thresholds, and availability state.

## Important APIs/data structures
- Static descriptor tables: `aead_list`, `aalg_list`, `ealg_list`, and `calg_list`.
- `struct xfrm_algo_list` binds a descriptor table to a crypto availability probe.
- Lookup exports include `xfrm_aalg_get_byid()`, `xfrm_ealg_get_byid()`, `xfrm_calg_get_byid()`, `xfrm_aalg_get_byname()`, `xfrm_ealg_get_byname()`, `xfrm_calg_get_byname()`, and `xfrm_aead_get_byname()`.
- Index exports include `xfrm_aalg_get_byidx()` and `xfrm_ealg_get_byidx()`.
- `xfrm_probe_algs()`, `xfrm_count_pfkey_auth_supported()`, and `xfrm_count_pfkey_enc_supported()` support PF_KEY capability reporting.

## Control flow
Lookup calls route through `xfrm_find_algo()`, which scans the chosen descriptor table, optionally probes crypto availability with `crypto_has_aead()`, `crypto_has_ahash()`, `crypto_has_skcipher()`, or `crypto_has_acomp()`, caches the availability result, and returns the matching descriptor. PF_KEY count helpers only count available descriptors marked `pfkey_supported`.

## Dependencies
The file depends on the kernel crypto API, PF_KEY numeric algorithm IDs, XFRM descriptor definitions from `<net/xfrm.h>`, and optional ESP definitions when ESP protocols are enabled.

## Integration points
State creation and user configuration paths use these helpers to validate requested algorithms and fill XFRM transform metadata. PF_KEY uses probing and count helpers to advertise supported algorithms. IPComp uses compression descriptor thresholds through `xfrm_calg_get_byname()`.

## Risks
Descriptor metadata must match IPsec standards and crypto API names. Inaccurate key lengths, IV lengths, ICV truncation sizes, or PF_KEY IDs can cause negotiation failures or invalid SAs. Availability is cached after probing, so hot crypto module changes rely on probe paths being called appropriately.

## Test/build signals
Build with `CONFIG_XFRM_ALGO` and the selected crypto primitives. Runtime signals include successful lookup by PF_KEY ID and name, correct handling of AEAD ICV lengths, PF_KEY supported counts after `xfrm_probe_algs()`, and SA creation failures for absent or mismatched algorithms.
