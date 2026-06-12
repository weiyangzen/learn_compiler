# Research: sources/linux/arch/powerpc/include/asm/fadump-internal.h

## Purpose
Defines the internal data structures, constants, and platform callback table that drive PowerPC firmware-assisted dump capture and processing.

## Important APIs/data structures
Key items are `FADUMP_MAX_MEM_REGS`, `FADUMP_REGISTER/UNREGISTER/INVALIDATE`, `fadump_str_to_u64()`, `FADUMP_CRASH_INFO_MAGIC*`, `struct fadump_crash_info_header`, `struct fadump_memory_range`, `struct fadump_mrange_info`, `struct fw_dump`, `struct fadump_ops`, and helper declarations like `fadump_setup_cpu_notes_buf()`, `fadump_regs_to_elf_notes()`, `fadump_update_elfcore_header()`, `is_fadump_reserved_mem_contiguous()`, `rtas_fadump_dt_scan()`, and `opal_fadump_dt_scan()`.

## Control flow
Boot or crash-dump code fills a `fw_dump` instance, uses the ops table to size metadata, register/unregister/invalidate dumps, process captured state, and optionally trigger a dump. The crash-info header embeds register state and CPU masks so a later kernel can reconstruct vmcore metadata. Under `CONFIG_PRESERVE_FA_DUMP`, the structure is reduced to minimal state.

## Dependencies
Relies on kernel types such as `struct pt_regs`, `struct cpumask`, and `struct seq_file` from includers, and on config guards for preserve mode, pSeries, and PowerNV.

## Integration points
Used by PowerPC fadump implementations backed by RTAS or OPAL firmware and by vmcore note/header generation paths.

## Risks
This is versioned on-disk/in-memory crash metadata. The comments explicitly warn about append-only evolution of `fadump_crash_info_header`; violating that would break cross-kernel dump compatibility.

## Test/build signals
Build signals include fadump-enabled kernel compilation in RTAS and OPAL modes. Runtime confidence comes from successful dump registration, capture, reboot into the dump kernel, and vmcore extraction.
