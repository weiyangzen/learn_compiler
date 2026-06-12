# Research: sources/linux/arch/loongarch/kernel/machine_kexec_file.c

## Purpose
Supplies LoongArch `kexec_file_load` support: loader registration, ELF core header preparation for crash kernels, initrd placement, and command-line rewriting for the next kernel.

## Important APIs/data structures
- `kexec_file_loaders[]` advertises `kexec_efi_ops` and `kexec_elf_ops`.
- `arch_kimage_file_post_load_cleanup()` releases architecture-owned ELF header allocations after load failure or teardown.
- `load_other_segments()` appends ancillary segments and rewrites `image->arch.cmdline_ptr`.
- `struct kexec_buf` drives placement of ELF headers and initrd segments.

## Control flow
- The file-load path prepends `"kexec_file "` to the future command line so later boot-time code can detect file-loaded kernels.
- For crash kernels, `prepare_elf_headers()` enumerates memory ranges, excludes crashkernel reservations, builds ELF64 headers, and `kexec_add_buffer()` places them in target memory.
- `cmdline_add_mem()` and `cmdline_add_elfcorehdr()` append crash-kernel memory windows and ELF header location metadata.
- If an initrd is provided, `load_other_segments()` allocates it within the architecture’s placement window, appends `initrd=start,size`, and finally appends the original caller-supplied command line.
- On placement failure it rolls `image->nr_segments` back to the original count.

## Dependencies
- Generic file-based kexec helpers, crash dump helpers, memblock iteration, and vmalloc/kfree APIs.
- Crash resource descriptors such as `crashk_res` and `crashk_low_res`.
- Later boot-time relocation logic in `relocate.c`, which disables KASLR when it sees the `kexec_file` token.

## Integration points
- Feeds architecture fields consumed by `machine_kexec_prepare()` and `machine_kexec()`.
- The generated `elfcorehdr=` and `mem=` arguments are part of the dump-kernel ABI with user-space crash tools.
- Cleanup hooks prevent leaked `elf_headers` allocations on repeated loads.

## Risks
- Command-line growth is bounded by `COMMAND_LINE_SIZE`; overflows abort the load.
- Initrd placement rules assume a specific low-memory visibility window relative to the kernel image.
- Crash header generation depends on memory exclusion being exact; mistakes would expose reserved crash memory to the new kernel.

## Test/build signals
- Newer file-based kexec support is evident from this file’s 2025 copyright and loader table.
- Useful runtime signals include `kexec_dprintk()` placement logs and successful crash kernel boots with valid `elfcorehdr`.
- Build coverage comes from enabling kexec-file and crash-dump options on LoongArch.
