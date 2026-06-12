# Research: sources/linux/arch/riscv/kernel/kexec_elf.c

## Purpose
Implements ELF `vmlinux` loading for `kexec_file_load` on RISC-V.

## Important APIs/Data Structures
- Loader backend `const struct kexec_file_ops elf_kexec_ops`.
- `elf_kexec_load()`.
- Helpers `riscv_kexec_elf_load()` and `elf_find_pbase()`.
- Uses `struct kexec_elf_info`, `struct kexec_buf`, and ELF program headers.

## Control Flow
`elf_kexec_load()` parses the incoming ELF image, scans PT_LOAD headers to discover the lowest physical and virtual base addresses, allocates a suitably aligned physical memory hole for the relocated image, and computes the new kernel entry address. It then iterates PT_LOAD segments, adding each as a buffer at its rebased physical destination, and finally delegates initrd/cmdline/DTB setup to `load_extra_segments()`.

## Dependencies
Depends on generic kexec ELF parsing, memblock/memory-hole location support, and the shared extra-segment loader in `machine_kexec_file.c`.

## Integration Points
Registered as one of the file-loader backends in `machine_kexec_file.c` and feeds the common RISC-V extra segment path used by both ELF and flat image loading.

## Risks
- Correct rebasing depends on consistent PT_LOAD physical/virtual layout assumptions.
- Boot protocol alignment requirements are hard-coded via `PMD_SIZE`, so loader and kernel image format must stay aligned.

## Test/Build Signals
- `elf_kexec_ops` registration is the key integration signal.
- Runtime logs and a correct `image->start` after ELF loading validate the path.
