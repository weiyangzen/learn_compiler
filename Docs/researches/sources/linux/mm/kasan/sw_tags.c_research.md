# Research: sources/linux/mm/kasan/sw_tags.c

## Purpose
`sw_tags.c` implements the core software tag-based KASAN runtime. It initializes per-CPU tag generation, validates access tags against shadow tags, exposes compiler HWASAN load/store callbacks, tags memory ranges, and turns tag mismatch traps into KASAN reports.

## Important APIs and Data Structures
- Initialization: `kasan_init_sw_tags()`.
- Tag generation: per-CPU `prng_state` and `kasan_random_tag()`.
- Access checks: `kasan_check_range()` and `kasan_byte_accessible()`.
- Compiler ABI exports: `__hwasan_load{1,2,4,8,16}_noabort()`, `__hwasan_store{1,2,4,8,16}_noabort()`, `__hwasan_loadN_noabort()`, `__hwasan_storeN_noabort()`, and `__hwasan_tag_memory()`.
- Fault bridge: `kasan_tag_mismatch()`.

## Control Flow
Initialization seeds each possible CPU's PRNG from cycle counters, initializes common tag state with `kasan_init_tags()`, enables KASAN, and logs the selected stacktrace mode. On each checked access, `kasan_check_range()` rejects zero sizes, detects wrapped ranges, extracts the pointer tag, ignores the native kernel tag `KASAN_TAG_KERNEL`, resets the address tag, validates metadata coverage, and scans all shadow tag bytes covered by the access. The first mismatch calls `kasan_report()`.

Compiler HWASAN callbacks simply call `kasan_check_range()` with the encoded size and access direction. `__hwasan_tag_memory()` writes tag values through `kasan_poison()`, and `kasan_tag_mismatch()` decodes hardware/software trap metadata into report size and write/read direction.

## Dependencies
The file depends on common tag state from `tags.c`, shadow poisoning from `shadow.c`, KASAN reporting, per-CPU state, low-cost randomness, slab and vmalloc headers, and compiler-emitted HWASAN ABI calls.

## Integration Points
- Slab/vmalloc allocators use `kasan_random_tag()` and `__hwasan_tag_memory()`-equivalent paths to assign tags.
- Compiler instrumentation calls the exported `__hwasan_*` symbols.
- Common reporting in `report.c` and software-tag report helpers in `report_sw_tags.c` turn mismatches into diagnostics.
- The `KASAN_TAG_KERNEL` exception integrates with highmem/kmap pointer-tag loss behavior.

## Risks
- The PRNG is intentionally weak and non-atomic; this is a performance/debugging tradeoff and can repeat tags across preemption contexts.
- Address arithmetic wrap is treated as a reportable invalid range; callers must not sanitize it away before checking.
- Skipping `KASAN_TAG_KERNEL` avoids kmap false positives but also means accesses through native kernel tags bypass software-tag checks.
- Shadow tag scanning is byte-by-byte over granules and can race with retagging by concurrent allocation/free.

## Test/Build Signals
- Build with `CONFIG_KASAN_SW_TAGS`.
- Tests should validate load/store ABI symbols, `KASAN_TAG_KERNEL` bypass, wrapped range reporting, multi-granule tag mismatch detection, and `kasan_byte_accessible()` behavior.
- Boot log should show `KernelAddressSanitizer initialized (sw-tags, stacktrace=...)`.
