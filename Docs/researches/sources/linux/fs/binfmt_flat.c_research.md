# Research: sources/linux/fs/binfmt_flat.c

## Purpose
This file implements the Linux `bFLT` flat executable loader, used mainly by embedded and no-MMU systems. It validates flat headers, maps or copies text/data, handles optional gzip-compressed flat images, applies relocations, builds the initial user stack, and transfers control to the executable entry point.

## Important APIs/Data Structures
- `flat_format` is the registered `struct linux_binfmt` with `.load_binary = load_flat_binary`.
- `struct lib_info` tracks the loaded program and shared-library slots, including `start_code`, `start_data`, `start_brk`, `text_len`, `entry`, `build_date`, and `loaded`.
- `create_flat_tables()` constructs argc/argv/envp tables in user memory.
- `decompress_exec()` exists under `CONFIG_BINFMT_ZFLAT` and inflates gzip payloads with zlib.
- `calc_reloc()`, `old_reloc()`, `skip_got_header()`, and architecture hooks `flat_get_relocate_addr()`, `flat_get_addr_from_rp()`, and `flat_put_addr_at_rp()` implement relocation logic.

## Control Flow
`load_flat_binary()` computes extra stack needs for argv/envp and argument strings, calls `load_flat_file()`, updates shared-library data-start slots, sets the active binfmt, creates argument pages/tables differently for MMU and no-MMU builds, applies optional platform register initialization, finalizes exec, and calls `start_thread()`.

`load_flat_file()` interprets `struct flat_hdr` from `bprm->buf`, validates magic, revision, size sanity, compression support, and `RLIMIT_DATA`, then calls `begin_new_exec()`. It maps text/data either as separate ROM text plus RAM data on no-MMU non-RAM images, or as a combined allocation for RAM/gzip/MMU cases. It reads or decompresses text/data, initializes `current->mm` code/data/brk fields, records `lib_info`, relocates GOT and relocation-table entries, flushes instruction cache, and clears BSS/brk/stack slack.

## Dependencies
The file depends on exec, mm, user-copy, zlib, flat-format, and architecture support. It uses `vm_mmap()`, `vm_munmap()`, `read_code()`, `kernel_read()`, `clear_user()`, `copy_to_user()`, `setup_arg_pages()`, `transfer_args_to_stack()`, `flush_icache_user_range()`, `set_personality()`, and `start_thread()`.

## Integration Points
The loader is installed by `register_binfmt()` from `core_initcall(init_flat_binfmt)`. It integrates with kernel exec lifecycle through `begin_new_exec()`, `setup_new_exec()`, `set_binfmt()`, `finalize_exec()`, and architecture-specific flat relocation/initialization hooks. Kconfig options such as `CONFIG_BINFMT_ZFLAT`, `CONFIG_BINFMT_FLAT_OLD`, `CONFIG_BINFMT_FLAT_ARGVP_ENVP_ON_STACK`, and no-MMU settings materially change behavior.

## Risks
- Relocation accepts executable-provided offsets; failures signal `SIGSEGV` and return `RELOC_FAILED`, so bounds checks are critical.
- Mixed endian handling for relocation values depends on flags and arch hooks.
- Compressed-image parsing must reject malformed gzip headers and avoid buffer overruns.
- MMU and no-MMU memory layouts differ substantially.
- The source contains duplicated/unreachable `goto out_free_buf;` in the gzip magic check; it is harmless as written but is a maintenance smell.

## Test/Build Signals
Build signals include compiling with and without `CONFIG_MMU`, `CONFIG_BINFMT_ZFLAT`, and `CONFIG_BINFMT_FLAT_OLD`. Runtime signals include successful execution of simple bFLT binaries, rejection of bad magic/revision/oversized headers, relocation tests for GOTPIC and relocation-table entries, compressed flat execution when enabled, and stack argv/envp correctness.
