# Research: sources/linux/arch/x86/kernel/cpu/cpuid_0x2_table.c

## Purpose
`cpuid_0x2_table.c` is a data-only translation table for legacy Intel CPUID leaf `0x2` cache and TLB descriptors. It gives the cacheinfo code a stable mapping from raw descriptor bytes to cache level/type/size or TLB entry metadata when deterministic cache parameters (leaf `0x4`) are unavailable.

## Important APIs/Data Structures
- The file defines two initialization macros:
  - `CACHE_ENTRY()` populates a `leaf_0x2_table` element with cache type and size in KiB.
  - `TLB_ENTRY()` populates a descriptor with TLB type and entry count.
- `const struct leaf_0x2_table cpuid_0x2_table[256]` is the exported lookup array indexed directly by descriptor byte value.
- The table encodes L1/L2/L3 cache sizes and some TLB descriptors using enums/types declared in architecture headers.

## Control Flow
- There is no executable control flow here. Runtime code in `cacheinfo.c` reads CPUID leaf `0x2`, iterates the returned descriptors, and indexes this table to accumulate cache sizes or interpret TLB descriptors.
- The lookup path is intentionally O(1): descriptor byte to prebuilt table slot, with zero/unfilled entries meaning “no known translation”.

## Dependencies
- Depends on `linux/sizes.h` for size constants and on `asm/cpuid/types.h` plus local CPU header types for the `leaf_0x2_table` layout and enum values.
- Consumed primarily by `intel_cacheinfo_0x2()` in `cacheinfo.c`.

## Integration Points
- Serves as the fallback cache-descriptor backend when `common.c`/`cacheinfo.c` identify an Intel-compatible CPU without deterministic cache leaf support.
- Impacts user-visible cache sizing indirectly through `x86_cache_size` and Linux cacheinfo leaf population on older or compatibility-mode CPUs.

## Risks
- As a fixed descriptor table, correctness depends entirely on the descriptor encoding matching the CPU manuals. A wrong entry silently poisons cache or TLB reporting.
- Because the table is legacy fallback logic, it may receive less test coverage than the leaf `0x4` path even though older hardware and some virtualized environments still depend on it.

## Test/Build Signals
- Build validation is minimal because the file is constant data.
- Runtime validation comes from correct cache sizing on CPUs that use the `intel_cacheinfo_0x2()` path and from consistent descriptor decoding against expected legacy Intel cache layouts.
