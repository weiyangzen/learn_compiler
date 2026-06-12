# Research: sources/linux/arch/mips/kernel/vpe.c

## Purpose
This file implements the MIPS VPE loader module that accepts an SP program through `/dev/vpe1`, relocates or copies it into execution memory, discovers the `__start` and `vpe_shared` symbols, and starts execution on the secondary virtual processing element. It is both a tiny ELF loader and the runtime control surface for the kernel's VPE support.

## Important APIs/Data Structures
- `struct vpe_control vpecontrol` is the global registry for VPE and TC objects, protected by `vpe_list_lock` and `tc_list_lock`.
- `get_vpe()`, `alloc_vpe()`, `release_vpe()`, `get_tc()`, and `alloc_tc()` manage tracked VPE/TC instances.
- `alloc_progmem()` and `release_progmem()` choose execution memory either from reserved top-of-memory space or dynamic kernel allocation, depending on configuration.
- The relocation pipeline is built from `layout_sections()`, `simplify_symbols()`, `apply_relocations()`, and per-relocation handlers such as `apply_r_mips_hi16()` and `apply_r_mips_lo16()`.
- `vpe_elfload()` is the central loader routine. It validates ELF metadata, lays out SHF_ALLOC sections, copies them into the target image, applies relocations, flushes icache, and finds required symbols.
- `vpe_open()`, `vpe_write()`, and `vpe_release()` expose the loader as a file-backed interface for userspace.
- `vpe_get_shared()` and `vpe_notify()` are exported integration helpers for other kernel code.

## Control Flow
- `vpe_open()` validates that only `VPE_MODULE_MINOR` is used, locates the target VPE, transitions it to `VPE_STATE_INUSE`, stops any previous run via registered notifiers, cleans the thread context, and allocates a staging buffer with `vmalloc()`.
- `vpe_write()` appends user bytes into that staging buffer and refuses oversized payloads.
- `vpe_release()` interprets the accumulated payload as ELF, calls `vpe_elfload()`, and if successful hands control to `vpe_run()`. On failure it clears `shared_ptr` so stale shared-memory metadata is not reused.
- `vpe_elfload()` splits into two paths:
  - `ET_REL`: assign temporary section addresses, lay out allocatable sections into a synthetic module image, simplify symbol values into direct addresses, and apply `REL`/`RELA` relocations.
  - `ET_EXEC`: copy PT_LOAD segments directly to physical addresses described in the program headers.
- After copying, the loader flushes instruction cache for the load range, scans the symbol table for `__start` and `vpe_shared`, and records them in the `struct vpe`.

## Dependencies
- Uses Linux file/module infrastructure: `struct file_operations`, `vmalloc`, `copy_from_user`, `module_init`, `module_exit`, and generic ELF definitions.
- Depends on MIPS MT/VPE support through `asm/vpe.h`, `asm/mips_mt.h`, `asm/mipsmtregs.h`, and helper routines such as `aprp_cpu_index()`, `cleanup_tc()`, and `vpe_run()`.
- Reuses module-style relocation helpers and data layout conventions, including a call to `apply_relocate_add()` for `SHT_RELA` sections.
- Requires instruction cache maintenance via `flush_icache_range()` because loaded code will execute outside the normal module loader path.

## Integration Points
- Acts as the load path for `/dev/vpe1`, so userspace tooling interacts with this file indirectly through ordinary file writes.
- Other kernel code can fetch the shared symbol area through `vpe_get_shared()` and register lifecycle callbacks through `vpe_notify()`.
- The symbol scan assumes guest images provide `__start`; optional AMVP-style shared-memory cooperation depends on a `vpe_shared` symbol.

## Risks
- Relocation coverage is intentionally narrow: only a subset of MIPS relocation types is supported, so unfamiliar toolchains or link layouts may fail load-time.
- The loader assumes a very simple SP environment without TLBs, making address assumptions brittle if the payload was not linked for this execution model.
- `get_vpe()` compares against `VPE_MODULE_MINOR` rather than the `minor` argument, so the implementation is effectively single-device despite the API shape.
- Load-time memory handling mixes `vmalloc`, `kzalloc`, and optionally reserved top-of-memory allocation, so misconfiguration can lead to hard-to-debug execution failures rather than clean loader errors.
- A missing `vpe_shared` symbol is tolerated, which keeps execution possible but silently disables some coordination features.

## Test/Build Signals
- Built as a GPL kernel module with `module_init(vpe_module_init)` and `module_exit(vpe_module_exit)`.
- Emits strong loader diagnostics such as truncated ELF length, unsupported format, relocation failure, or missing `__start`.
- Uses `pr_debug()` extensively around relocation and section placement, which is a useful signal when validating new VPE images.
- Successful loads log the destination address and final `"elf loaded"` message, which is the clearest positive runtime signal in this file.
