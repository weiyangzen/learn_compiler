# Research: sources/linux/arch/mips/mm/sc-rm7k.c

## Purpose
Handles RM7000 secondary and tertiary cache control. It supplies DMA maintenance, uncached enable paths, tertiary-cache probing, and global cache-ops registration.

## Important APIs/data structures
- Secondary-cache DMA hooks: `rm7k_sc_wback_inv()` and `rm7k_sc_inv()`.
- Enable/disable helpers: `rm7k_sc_enable()`, `rm7k_sc_disable()`, `rm7k_tc_enable()`, `rm7k_tc_disable()`.
- Probe logic: `__probe_tcache()` discovers tertiary-cache size by wraparound testing.
- Global state: fixed `scache_size`, variable `tcache_size`, and `rm7k_tcache_init`.
- `rm7k_sc_ops` is installed through `bcops`.

## Control flow
`rm7k_sc_init()` first exits if the CPU reports no secondary cache, then fills `current_cpu_data.scache`, enables the secondary cache if needed, and registers secondary-cache ops. It then checks for tertiary-cache presence, probes the size in uncached mode when necessary, enables that cache, and records minimal `current_cpu_data.tcache` geometry.

## Dependencies
Uses CP0 config/tag operations, uncached execution via `run_uncached()`, generic R4k cache helpers, and Linux debug/bitops infrastructure.

## Integration points
Serves as the RM7000-specific implementation behind the architecture `bcops` abstraction. Tertiary-cache handling extends beyond the common two-level cache model by piggybacking on the same init path.

## Risks
The tertiary-cache probe is heuristic and depends on precise cache-tag behavior over an 8 MiB probe window. The DMA comments admit the primary-cache side is not ideal, and uncached enable code is inherently sensitive to sequencing.

## Test/build signals
Probe-time `pr_info` output for secondary and tertiary cache sizes provides runtime confirmation. Real validation requires RM7000 hardware or an accurate model because much of the behavior is CP0/cache-specific.
