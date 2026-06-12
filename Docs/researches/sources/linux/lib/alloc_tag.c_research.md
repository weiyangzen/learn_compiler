# Research: sources/linux/lib/alloc_tag.c

## Purpose
`alloc_tag.c` implements memory allocation profiling support based on code tags. It tracks allocation bytes/calls by allocation site, exposes `/proc/allocinfo`, manages page-allocation tag references, supports optional compressed tag references, and handles module allocation-tag storage and cleanup.

## Important APIs/Data Structures
- `mem_alloc_profiling_key` and `mem_profiling_compressed` are static keys controlling profiling and compressed tag-reference mode.
- `alloc_tag_cttype` is the registered code-tag type for allocation tags.
- `struct allocinfo_private` stores a `codetag_iterator` and header-print state for seq-file output.
- `kernel_tags` and `module_tags` describe kernel and module allocation-tag sections.
- `alloc_tag_top_users()` exports top allocation sites sorted by live bytes.
- `pgalloc_tag_split()` and `pgalloc_tag_swap()` preserve page allocation tags across folio splitting and tag swapping.
- `page_alloc_tagging_ops` exports page extension sizing, need, and init callbacks.
- Under `CONFIG_MODULES`, `mod_area_mt`, `vm_module_tags`, and helper routines reserve, populate, and release module tag storage.
- Under `CONFIG_MEM_ALLOC_PROFILING_DEBUG`, early PFN tracking records page allocations before page extensions are ready.

## Control Flow
Early boot may parse `sysctl.vm.mem_profiling=` through `setup_early_mem_profiling()`, setting support, enabled state, and compressed mode. `alloc_tag_sec_init()` locates the built-in alloc-tag section via kallsyms in compressed mode and verifies the number of tags fits available page-flag bits. Later `alloc_tag_init()` registers the sysctl, creates `/proc/allocinfo`, reserves virtual space for module tags if modules are enabled, and registers the allocation tag type with codetag.

`/proc/allocinfo` iteration locks the codetag module list, walks codetags, prints a versioned header once, and formats bytes/calls plus codetag location. Module tag allocation reserves aligned ranges in a maple tree, populates backing pages with `vm_module_tags_populate()`, handles KASAN shadow/unpoisoning, allocates per-cpu counters on module load, and releases or marks stale areas at unload depending on live counters.

## Dependencies
- Includes allocation-tag, code-tag, page-extension, procfs, sysctl, module, execmem, KASAN, kmemleak, maple tree, RCU, seq-file, and vmalloc-related kernel headers.
- Consumes `CONFIG_MEM_ALLOC_PROFILING`, `CONFIG_MEM_ALLOC_PROFILING_ENABLED_BY_DEFAULT`, `CONFIG_ARCH_MODULE_NEEDS_WEAK_PER_CPU`, `CONFIG_MODULES`, `CONFIG_MEM_ALLOC_PROFILING_DEBUG`, and `CONFIG_SYSCTL`.
- Uses codetag APIs, page tag reference APIs, static branches, kallsyms lookup, procfs seq operations, module callbacks, page bulk allocation, vmap, and KASAN module-shadow helpers.

## Integration Points
- Built from the lib Makefile when `CONFIG_MEM_ALLOC_PROFILING` is enabled.
- Exposes `/proc/allocinfo` and `vm.mem_profiling` sysctl when supported.
- Registers a codetag type for allocation-tag sections emitted by instrumented allocation sites.
- Integrates with page extensions through `page_alloc_tagging_ops`, with module loading through codetag section callbacks, with KASAN for module shadow handling, and with kmemleak for per-cpu counter false-positive suppression.

## Risks
- Compressed mode depends on available unused page-flag bits; too many built-in or module tags disables profiling.
- Module tag storage must maintain alignment compatible with `struct alloc_tag`; bad alignment shuts down profiling.
- The module unload path intentionally preserves areas with live allocations and logs them; incorrect cleanup can leak metadata or lose leak diagnostics.
- Static-key transitions are constrained by `mem_profiling_support`; allowing sysctl re-enable after shutdown would be unsafe.
- Debug early-PFN tracking has a fixed 8192-entry buffer and accepts a small race when clearing empty refs.
- The proc output and `alloc_tag_top_users()` iterate under codetag module-list locks; locking mistakes can race module unload or block non-sleeping callers.

## Test/Build Signals
- Build signal: `CONFIG_MEM_ALLOC_PROFILING` builds `alloc_tag.o`; module, sysctl, debug, KASAN, and compressed configurations should compile independently.
- Boot signal: early parameter parsing logs whether profiling is enabled and whether compression is used; unsupported or over-capacity configurations log shutdown messages.
- Runtime signal: `/proc/allocinfo` exists, starts with `allocinfo - version: 2.0`, and reports changing byte/call counts under allocation workloads.
- Module signal: loading/unloading modules with allocation tags allocates counters, preserves live-tag diagnostics, and frees unused areas.
- Page signal: folio split/swap paths preserve allocation tag references when profiling is enabled.

