# Research: sources/linux/arch/sh/mm/cache-debugfs.c

## Purpose
- Implements debugfs inspection of SH L1 cache contents and metadata, for both instruction and data caches on supported CPUs.

## Important APIs/Data Structures
- Important interfaces include `cache_debugfs_show()`, `DEFINE_SHOW_ATTRIBUTE(cache_debugfs)`, and `cache_debugfs_init()`.
- Locally defined functions include cache_debugfs_show, cache_debugfs_init.

## Control Flow
- A debugfs read selects I-cache or D-cache mode, temporarily switches to uncached execution, walks cache ways/sets, formats valid lines, and returns to cached execution.

## Dependencies
- Includes architecture and kernel interfaces: linux/init.h, linux/module.h, linux/debugfs.h, linux/seq_file.h, asm/processor.h, linux/uaccess.h, asm/cache.h, asm/io.h.
- Depends on SH cache register layout, `current_cpu_data`, uncached-execution helpers, and debugfs/seq_file support.

## Integration Points
- Registers setup/init hooks: module_init(cache_debugfs_init);.
- Purely diagnostic, but tightly coupled to SH cache hardware layout.

## Risks
- Because it touches cache arrays directly, stale hardware assumptions can skew debug output or perturb the system if uncached transitions are mishandled.

## Test/Build Signals
- File size is 109 lines, which is a rough signal of maintenance complexity and review surface.
- `module_init(cache_debugfs_init)` and the created `dcache`/`icache` files are the main signals; runtime validation requires supported SH4 debugfs access.
