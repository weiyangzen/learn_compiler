# Research: sources/linux/arch/powerpc/kernel/proc_powerpc.c

## Purpose
This file creates PowerPC-specific `/proc` entries, most notably `/proc/powerpc/systemcfg` on PPC64 and the `/proc/powerpc` and `/proc/powerpc/rtas` directory structure used by other PowerPC subsystems.

## Important APIs/Data Structures
- `struct systemcfg *systemcfg` backed by `systemcfg_data_store`, a page-aligned one-page buffer.
- Proc handlers:
  - `page_map_seek()`
  - `page_map_read()`
  - `page_map_mmap()`
  - `page_map_proc_ops`
- Init functions:
  - `proc_ppc64_init()`
  - `proc_ppc64_create()`

## Control Flow
- `proc_ppc64_create()` runs at `core_initcall` time, creates `/proc/powerpc`, adds `/proc/ppc64` symlink on PPC64, and if `/rtas` exists in the device tree it creates `/proc/powerpc/rtas` plus a compatibility symlink.
- `proc_ppc64_init()` runs later at `__initcall` time when `CONFIG_PPC64_PROC_SYSTEMCFG` is enabled:
  - fills the `systemcfg` page with eye-catcher, version, PVR, platform bits, memory size, and L1 cache geometry
  - creates `powerpc/systemcfg` using procfs ops that support read, seek, and mmap of exactly one page.
- `page_map_read()` exposes the in-memory page via `simple_read_from_buffer()`.
- `page_map_mmap()` remaps the backing physical page directly into userspace if the VMA is no larger than `PAGE_SIZE`.

## Dependencies
- Procfs APIs: `proc_mkdir()`, `proc_symlink()`, `proc_create_data()`, `proc_set_size()`.
- OF tree for RTAS presence check: `of_find_node_by_path("/rtas")`.
- PPC64 CPU/cache globals: `ppc64_caches`, `mfspr(SPRN_PVR)`, firmware feature flags.
- Memory topology: `memblock_phys_mem_size()`.

## Integration Points
- User-space tools that historically consume `/proc/powerpc/systemcfg` depend on this ABI.
- RTAS drivers rely on the `/proc/powerpc/rtas` directory existing early so they can populate child entries later.

## Risks
- `systemcfg` is a fixed one-page ABI surface; any accidental layout drift in `struct systemcfg` would be user-visible.
- `page_map_mmap()` maps kernel memory directly read-only by convention of the proc entry; misuse of permissions or size checks would be security-sensitive.
- Failure to create proc entries returns nonzero init status but does not provide fallback behavior.

## Test/Build Signals
- Build signals: `core_initcall(proc_ppc64_create)` and `__initcall(proc_ppc64_init)`.
- Runtime signals:
  - `/proc/powerpc`, `/proc/ppc64`, and optional `/proc/powerpc/rtas` should exist
  - `/proc/powerpc/systemcfg` should be exactly one page, readable and mmappable on PPC64 builds with the config enabled.
