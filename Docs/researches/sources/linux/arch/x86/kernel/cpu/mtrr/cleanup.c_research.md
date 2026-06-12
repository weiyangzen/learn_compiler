# Research: sources/linux/arch/x86/kernel/cpu/mtrr/cleanup.c

## Purpose
This file contains the MTRR sanitizer and memory-trimming logic. It analyzes existing variable MTRR layouts, searches for a more compact write-back/uncacheable covering when BIOS programmed suboptimal entries, rewrites MTRRs when safe, and can trim RAM ranges that remain uncached due to broken firmware setups.

## Important APIs/Data Structures
- `struct var_mtrr_range_state` and `struct var_mtrr_state`: working models for synthesized variable MTRR layouts.
- `struct mtrr_cleanup_result result[NUM_RESULT]`: records candidate granularity/chunk-size search outcomes.
- Core routines:
  - `x86_get_mtrr_mem_range()`
  - `x86_setup_var_mtrrs()`
  - `mtrr_calc_range_state()`
  - `mtrr_search_optimal_index()`
  - `mtrr_cleanup()`
  - `mtrr_trim_uncached_memory()`
  - `amd_special_default_mtrr()`
- Boot parameters:
  - `enable_mtrr_cleanup`
  - `disable_mtrr_cleanup`
  - `mtrr_chunk_size`
  - `mtrr_gran_size`
  - `mtrr_spare_reg_nr`
  - `disable_mtrr_trim`

## Control Flow
During boot, `mtrr_bp_init()` in `mtrr.c` calls `mtrr_cleanup()` after reading the hardware state. `mtrr_cleanup()` first rejects unsupported situations, snapshots current ranges, ensures the default type is UC and the current mix is only WB/UC, builds an abstract RAM coverage map, then either tries user-specified granularity/chunk-size values or exhaustively searches candidate pairs. If it finds a zero-loss layout using an acceptable number of registers, it rewrites the variable MTRR state with `set_var_mtrr_all()`.

Separately, `mtrr_trim_uncached_memory()` checks whether the highest WB-covered PFN reaches all RAM. If not, it updates the e820 map to reserve uncovered holes or top-of-memory tails, effectively sacrificing RAM instead of using uncached memory accidentally.

## Dependencies
- Depends on the common MTRR state from `mtrr.h` / `generic.c`, range utilities, e820 APIs, PCI/CPU init infrastructure, and early-parameter parsing.
- Uses `mtrr_if->get()` to read live hardware state and `fill_mtrr_var_range()`/`set_var_mtrr_all()` to stage replacements.

## Integration Points
- Called from `mtrr.c` boot initialization.
- Consumes `mtrr_tom2` and `amd_special_default_mtrr()` knowledge to handle AMD top-of-memory write-back behavior above 4 GiB.
- Can mutate the hardware MTRR state and the e820 memory map, so it affects both caching policy and visible RAM.

## Risks
- This code rewrites firmware-programmed caching policy very early in boot; a wrong search result can create data-corrupting cache type holes.
- The search heuristics intentionally assume only WB and UC variable MTRRs for cleanup. Mixed-type systems are left untouched.
- Memory trimming is intentionally destructive; false positives permanently hide RAM from the kernel.
- Search-space and range arithmetic are complex and heavily dependent on PFN/kilobyte conversions.

## Test/Build Signals
- Build signal: when `CONFIG_MTRR_SANITIZER` is disabled, `mtrr_cleanup()` becomes a stub returning 0.
- Runtime signals: informative logs print total covered RAM, chosen granularity/chunk size, and loud BIOS bug warnings when RAM is trimmed.
- Safety signal: `mtrr_cleanup()` only commits when it finds a non-bad candidate, otherwise it leaves the original configuration in place.
