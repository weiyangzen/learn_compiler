# Research: sources/linux/arch/riscv/kernel/machine_kexec_file.c

## Purpose
Provides the RISC-V `kexec_file_load` orchestration layer: backend registration, crash-kernel ELF core header setup, purgatory relocation support, initrd/cmdline/FDT segment loading, and post-load cleanup.

## Important APIs/Data Structures
- Backend registry `kexec_file_loaders[]` with `elf_kexec_ops` and `image_kexec_ops`.
- Cleanup hook `arch_kimage_file_post_load_cleanup()`.
- Crash helpers `prepare_elf_headers()` and `setup_kdump_cmdline()`.
- Relocation support `arch_kexec_apply_relocations_add()`.
- Shared segment loader `load_extra_segments()`.
- Numerous immediate-encoding macros for applying purgatory relocations.

## Control Flow
After a backend-specific kernel image is loaded, `load_extra_segments()` optionally builds crash ELF headers and extends the command line with `elfcorehdr=...`, optionally loads purgatory and patches its `riscv_kernel_entry` symbol, then places the initrd and a freshly built kexec DTB into memory. Separate purgatory relocation handling walks ELF RELA entries and patches branch/jump/immediate encodings directly inside the purgatory buffer. Post-load cleanup frees the cached FDT and ELF header buffers and delegates to generic image cleanup.

## Dependencies
Depends on generic kexec, ELF, OF/FDT, vmalloc, crash dump helpers, and backend loaders from `kexec_elf.c` and `kexec_image.c`.

## Integration Points
This file is the common glue for all file-based kexec loading in the subset. It connects backend-specific kernel loading to machine-level execution in `machine_kexec.c`.

## Risks
- Crash-kernel command-line growth is bounded by `COMMAND_LINE_SIZE`; overflow aborts setup.
- The relocation code handles a specific subset of RISC-V relocation types and assumes certain pairing behavior for PC-relative relocations.
- Resource cleanup must stay synchronized with all successful and failing segment-load paths.

## Test/Build Signals
- `kexec_file_loaders[]` is the main registration signal.
- Runtime logs from purgatory, initrd, DTB, and elfcorehdr placement validate the path.
