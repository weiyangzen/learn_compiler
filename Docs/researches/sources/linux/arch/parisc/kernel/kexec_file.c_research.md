# Research: sources/linux/arch/parisc/kernel/kexec_file.c

## Purpose
`kexec_file.c` implements PA-RISC support for `kexec_file_load` using ELF kernels. It loads the kernel image, converts segment addresses into physical addresses, and places optional initrd and command-line buffers into the kexec image.

## Important APIs/data structures
- `elf_load(...)`: PA-RISC loader callback for ELF kernels.
- `kexec_elf_ops`: `struct kexec_file_ops` instance using `kexec_elf_probe` and `elf_load`.
- `kexec_file_loaders[]`: loader table exported to generic kexec code.
- Uses `struct kexec_buf`, `struct kexec_elf_info`, and `struct elfhdr`.

## Control flow
- `elf_load()`:
  - parses the kernel buffer with `kexec_build_elf_info()`
  - loads ELF segments via `kexec_elf_load()`
  - sets `image->start` from the ELF entry point, converted to physical via `__pa()`
  - rewrites each `image->segment[i].mem` to a physical address
  - if present, adds the initrd as a new segment with page alignment and records `image->arch.initrd_start/end`
  - if present, adds the command line as an aligned buffer placed between `PAGE0->mem_free + PAGE_SIZE` and the kernel load address, then records `image->arch.cmdline`
- The function returns `NULL` regardless of success or failure; status is carried through the generic helpers before `goto out`.

## Dependencies
- Generic ELF/kexec helpers from `linux/kexec.h` and `linux/elf.h`.
- Page-zero `mem_free` low-memory marker.
- PA-RISC physical-address conversion via `__pa()`.

## Integration points
- Generic `kexec_file_load` infrastructure walks `kexec_file_loaders[]` and uses `kexec_elf_ops` when the image probes as ELF.
- `machine_kexec()` later consumes the `image->arch` fields populated here to patch the relocation stub.

## Risks
- Address rewriting assumes loaded ELF segments and entry point should be treated as physical addresses at handoff time.
- Command-line placement is constrained to the range below `kernel_load_addr`; bad layout choices from the generic allocator would fail the load.
- The loader currently supports only ELF; there is no fallback for other image formats in this file.

## Test/build signals
- Successful `kexec_file_load` of an ELF `vmlinux` plus working initrd/cmdline handoff is the main runtime signal.
- `kexec_dprintk()` messages expose loaded kernel/initrd/cmdline addresses when enabled.
- Small file, little local validation beyond generic helper return codes.
