# Research: sources/linux/kernel/kexec_file.c

## Purpose
`kexec_file.c` implements the in-kernel `kexec_file_load` syscall path. It reads kernel/initrd/cmdline data from file descriptors, probes and loads a kernel image using registered file loaders, verifies signatures, integrates IMA and purgatory support, finds memory holes, creates kexec segments, and exchanges the prepared image into global kexec state.

## Important APIs and Data Structures
- Syscall: `SYSCALL_DEFINE5(kexec_file_load, ...)`.
- Loader dispatch: `kexec_image_probe_default()`, `kexec_image_load_default()`, and `kexec_image_post_load_cleanup_default()`.
- Placement APIs: `kexec_locate_mem_hole()` and `kexec_add_buffer()`.
- Purgatory APIs: `kexec_load_purgatory()`, `kexec_purgatory_get_symbol_addr()`, and `kexec_purgatory_get_set_symbol()`.
- Important state includes `struct kimage`, `struct kexec_buf`, `struct purgatory_info`, `struct kexec_segment`, and SHA256 digest regions.

## Control Flow
The syscall validates capability/limits through `kexec_load_permitted()`, validates flags, acquires `kexec_trylock()`, selects `kexec_image` or `kexec_crash_image`, and handles unload requests through the exchange path.

For loads, `kimage_file_alloc_init()` creates a file-mode `kimage`, marks crash type when requested, calls `kimage_file_prepare_segments()`, validates segments, allocates control pages, and optionally allocates a swap page. `kimage_file_prepare_segments()` reads the kernel and optional initrd, probes the image, verifies signatures when enabled, copies the command line, adds IMA/KHO buffers, then invokes the selected image loader.

After architecture preparation and vmcoreinfo copying, the syscall calculates purgatory digests, loads each segment through `kimage_load_segment()`, terminates the image, calls post-load hooks, frees temporary buffers, and swaps the image pointer into global state.

## Dependencies
This file depends on VFS file reading, IMA appraisal and measurement, lockdown/security hooks, SHA256 crypto, memblock or iomem resource walking, DMA contiguous allocation, ELF relocation types, architecture kexec hooks, and `kexec_internal.h`.

## Integration Points
- Main entry point for user-visible `kexec_file_load(2)`.
- Consumes architecture-provided `kexec_file_loaders`, `arch_kexec_kernel_image_probe()`, `arch_kexec_locate_mem_hole()`, relocation handlers, and post-load cleanup hooks.
- Supplies segment buffers to `kexec_core.c` and purgatory symbols/digests to architecture transition code.
- Coordinates with IMA via `ima_kexec_post_load()`, `ima_add_kexec_buffer()`, and `ima_kexec_cmdline()`.

## Risks
- The listed source contains duplicated tokens/lines, including a duplicated function parameter line in `kimage_file_prepare_segments()`, a duplicated `image = xchg(dest_image, image);`, duplicated `if (!sha_regions)`, and duplicated `ret = __kthread_cancel_work(work)` is in another file. These are strong compile or logic-risk signals for this subset.
- Signature policy is subtle: enforcement depends on `CONFIG_KEXEC_SIG_FORCE`, IMA appraisal, and lockdown state.
- Memory placement must avoid existing segments, excluded architecture ranges, crash ranges, driver-managed memory, and optional KHO handover memory.
- Purgatory relocation and symbol mutation depend on architecture support and exact ELF section metadata.

## Test/Build Signals
- Build with `CONFIG_KEXEC_FILE`, `CONFIG_KEXEC_SIG`, `CONFIG_IMA_KEXEC`, `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY`, crash dump, and memblock/resource variants.
- Runtime signals include successful signed and unsigned policy cases, normal and crash file loads, initrd/no-initrd paths, cmdline NUL validation, purgatory digest verification, and unload.
- Compile output should verify the duplicated parameter line and exchange line in the provided subset.
