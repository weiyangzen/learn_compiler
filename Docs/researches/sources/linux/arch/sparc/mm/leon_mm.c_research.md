# Research: sources/linux/arch/sparc/mm/leon_mm.c

## Purpose
Implements LEON-specific SRMMU probing and cache/TLB maintenance policy for SPARC32 systems. It provides a software page-table probe routine, LEON cache register inspection, and a `sparc32_cachetlb_ops` backend wired into architecture initialization.

## Important APIs/Data Structures
- Probe helpers: `leon_get_ctable_ptr`, `leon_swprobe`.
- Cache/TLB helpers: `leon_flush_icache_all`, `leon_flush_dcache_all`, `leon_flush_cache_all`, `leon_flush_tlb_all`, and wrapper variants for MM/page/range hooks.
- Policy helpers: `leon_flush_needed`, `leon_switch_mm`, `init_leon`.
- Static ops table: `leon_ops`.
- Global knobs: `leon_flush_during_switch`, `srmmu_swprobe_trace`.

## Control Flow
- `leon_swprobe` walks SRMMU context, PGD, PMD, and lower-level descriptors in software using LEON bypass loads, returning either the matching PTE and optional physical address or zero on failure.
- Cache/TLB helpers collapse most operations to full-cache or full-TLB flushes, reflecting simple LEON coherence behavior.
- `leon_flush_needed` reads cache geometry registers and decides whether context-switch cache flushes can be skipped for direct-mapped caches whose set size does not exceed a page.
- `init_leon` installs the LEON backend by setting `srmmu_name`, `sparc32_cachetlb_ops`, `poke_srmmu`, and the switch-flush policy.

## Dependencies
- Includes kernel/MM headers and SPARC ASI/LEON/TLB headers plus `mm_32.h`.
- Depends on LEON-specific ASIs, SRMMU macros, and the external `sparc32_cachetlb_ops` infrastructure.

## Integration Points
- Built for SPARC32 and selected when running on LEON hardware.
- Supplies the architecture-wide cache/TLB backend hooks used by generic SPARC32 MM code.
- `leon_swprobe` is a LEON-specific low-level debugging or translation aid beyond the generic MM paths.

## Risks
- The software probe logic mirrors hardware page-table walking rules manually; any mismatch with actual MMU encoding would yield misleading results.
- Many operations flush globally rather than selectively, which is simple but may hide performance issues or assumptions about LEON cache behavior.

## Test/Build Signals
- Built as `leon_mm.o` on SPARC32.
- Useful signals are correct LEON cache geometry reporting, sane context-switch behavior when flushes are disabled, and successful translations from `leon_swprobe` for representative mappings.
