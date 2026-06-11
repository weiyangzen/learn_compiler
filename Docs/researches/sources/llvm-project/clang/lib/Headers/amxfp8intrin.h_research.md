# Research: sources/llvm-project/clang/lib/Headers/amxfp8intrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxfp8intrin.h`
- Purpose: AMX FP8/BF8/HF8 dot-product intrinsics accumulating into FP32 tile outputs.
- Symbols/configuration: enabled on `__x86_64__`; `__DEFAULT_FN_ATTRS_FP8` targets `"amx-fp8"`; exports four typed functions (`__tile_dpbf8ps`, `__tile_dpbhf8ps`, `__tile_dphbf8ps`, `__tile_dphf8ps`) plus matching macro builtins.
- Dependencies/integration: each typed wrapper computes `(m,n,k)` from source tile metadata and writes back through `dst->tile`; depends on `__tile1024i` and AMX tile configuration from the base header.
- Risks/study notes: there are multiple near-identical entry points distinguished only by BF8/HF8 operand interpretation, so naming discipline matters; as with other AMX headers, shape agreement is entirely a caller/compiler contract.
