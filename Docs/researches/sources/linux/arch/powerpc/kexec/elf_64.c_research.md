# Research: sources/linux/arch/powerpc/kexec/elf_64.c

## Purpose
This file implements the PowerPC 64-bit ELF kernel image loader for the `kexec_file_load` path.

## Important APIs/Data Structures
- `elf64_load()` is the main loader routine.
- `struct kexec_elf_info`, `struct elfhdr`, and `struct kexec_buf` coordinate parsed ELF state and placement constraints.
- `kexec_elf64_ops` registers `.probe = kexec_elf_probe` and `.load = elf64_load`.

## Control Flow
The loader parses the input ELF image, constrains load buffers to RMA or crashkernel bounds, loads the kernel segments, loads purgatory, optionally adds crashdump-specific segments and dm-crypt keys, optionally rewrites the cmdline for kdump, loads an initrd, allocates and populates a new FDT, loads that FDT as another segment, and finally programs purgatory symbols with the slave code, FDT location, and kernel entry information.

## Dependencies
- Generic ELF/kexec helpers, FDT setup helpers, crashdump support, and PowerPC-specific helpers from `file_load.c` and `file_load_64.c`.
- OF/device-tree allocation helpers and reserved-memory enumeration.

## Integration Points
- Registered as the PowerPC file-loader implementation through `kexec_file_loaders[]` in `file_load_64.c`.
- Uses the shared purgatory setup and 64-bit FDT/crash-segment setup helpers.

## Risks
- Segment placement is constrained by PowerPC RMA/crashkernel rules; bad bounds handling can make the new kernel unbootable.
- This path owns many interdependent artifacts: ELF segments, purgatory, initrd, FDT, and crash metadata.

## Test/Build Signals
- Built when `CONFIG_KEXEC_FILE` is enabled.
- Runtime validation is successful `kexec_file_load` of ELF kernels, including crash-kernel-specific loads.
