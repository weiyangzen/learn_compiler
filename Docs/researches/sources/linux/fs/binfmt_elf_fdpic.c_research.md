# Research: sources/linux/fs/binfmt_elf_fdpic.c

## Purpose
This file implements the Linux binary-format handler for ELF FDPIC executables and, when enabled, FDPIC ELF core dumps. It registers a `linux_binfmt` at `core_initcall()` time, validates FDPIC-capable ELF headers, loads the main executable and optional interpreter, builds user stack/auxiliary-vector state, maps FDPIC load maps into userspace, and starts the new task image.

## Important APIs/Data Structures
- `elf_fdpic_format` is the registered `struct linux_binfmt`; it provides `.load_binary = load_elf_fdpic_binary` and optionally `.core_dump = elf_fdpic_core_dump`.
- `struct elf_fdpic_params` is the central loader state, carrying ELF header, program headers, flags, load map, entry address, dynamic address, and stack requirements.
- `struct elf_fdpic_loadmap` and `struct elf_fdpic_loadseg` describe runtime segment placement and are copied to userspace for the dynamic loader/debuggers.
- Core-dump support defines `struct elf_prstatus_fdpic`, `struct memelfnote`, and `struct elf_thread_status` to emit FDPIC-aware `NT_PRSTATUS`, `NT_PRFPREG`, `NT_PRPSINFO`, and `NT_AUXV` notes.

## Control Flow
`load_elf_fdpic_binary()` copies the initial ELF header from `bprm->buf`, rejects non-ELF or unsupported architecture/files, fetches program headers with `elf_fdpic_fetch_phdrs()`, scans for `PT_INTERP`, opens and validates the interpreter if present, derives executable-stack behavior, and then calls `begin_new_exec()`. After the point of no return it sets personality flags, prepares the mm layout, maps executable and interpreter via `elf_fdpic_map_file()`, allocates stack/brk as needed, builds stack tables with `create_elf_fdpic_tables()`, runs optional arch initialization, calls `finalize_exec()`, and starts execution with `start_thread()`.

`elf_fdpic_map_file()` counts `PT_LOAD` headers, allocates a load map, dispatches to the no-MMU constant-displacement loader or direct `vm_mmap()` loader, computes runtime addresses for entry, program headers, and dynamic section, verifies the dynamic section terminator, and coalesces adjacent segments on MMU builds.

Core dumps use a two-pass layout in `elf_fdpic_core_dump()`: collect thread notes, size headers/notes/data, emit ELF/program headers and notes, dump VMAs, then optional extra core data and extended numbering metadata.

## Dependencies
The loader depends on exec and mm helpers such as `begin_new_exec()`, `setup_new_exec()`, `setup_arg_pages()`, `vm_mmap()`, `read_code()`, `clear_user()`, `finalize_exec()`, and architecture hooks/macros including `elf_check_arch()`, `elf_check_fdpic()`, `ELF_FDPIC_PLAT_INIT`, `elf_fdpic_arch_lay_out_mm()`, and `start_thread()`. Core dumps depend on coredump, regset, task, and ELF core helpers.

## Integration Points
Registration happens through `register_binfmt(&elf_fdpic_format)` and `unregister_binfmt()`. Interpreter handling integrates with `open_exec()`, `would_dump()`, and `bprm_change_interp()`-style exec state indirectly through stack/auxv generation. The mm context stores FDPIC load map pointers in `current->mm->context.exec_fdpic_loadmap` and `interp_fdpic_loadmap`, which are later exposed in core notes.

## Risks
- Loader code crosses the `begin_new_exec()` point of no return; failures afterward must leave a coherent dying exec state.
- FDPIC segment mapping is sensitive to `PT_LOAD` offsets, page alignment, excess BSS clearing, and constant-displacement constraints.
- Dynamic-section validation reads from user-mapped memory; bad mappings or missing `DT_NULL` return `-ELIBBAD`.
- No-MMU and MMU branches diverge significantly, increasing configuration-specific risk.
- Core dump sizing must stay in sync with emitted notes and program headers, especially around `PN_XNUM`.

## Test/Build Signals
Build coverage is controlled by the kernel config that includes this binfmt and by `CONFIG_ELF_CORE` for core dumps. Useful signals include successful compilation for MMU and no-MMU FDPIC architectures, executing FDPIC binaries with and without interpreters, stack/auxv validation by the dynamic loader, and producing readable FDPIC core files with load-map notes.
