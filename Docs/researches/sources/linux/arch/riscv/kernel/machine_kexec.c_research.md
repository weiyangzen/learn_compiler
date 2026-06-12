# Research: sources/linux/arch/riscv/kernel/machine_kexec.c

## Purpose
Implements the non-file-specific RISC-V machine hooks for preparing, shutting down for, and jumping into a loaded kexec image.

## Important APIs/Data Structures
- `machine_kexec_prepare()`, `machine_kexec_cleanup()`.
- `machine_shutdown()`, `machine_crash_shutdown()`, `machine_kexec()`.
- Uses `struct kimage_arch`, `image->control_code_page`, `riscv_kexec_relocate`, and `riscv_kexec_norelocate`.

## Control Flow
Preparation scans image segments to find the DTB by checking FDT headers, records its destination physical address, and for normal kexec copies the relocation stub into the control code page and marks that page executable. Shutdown disables local interrupts and may stop non-boot CPUs. Crash shutdown additionally saves crash CPU state and masks interrupts. Final transfer in `machine_kexec()` chooses either the copied relocation stub or the crash no-relocate stub, flushes icache, logs target/FDT/hart information, and jumps to the chosen method with the indirection list head, entry address, FDT physical address, hart ID, and kernel VA/PA offset.

## Dependencies
Depends on generic kexec structures, FDT parsing, cache flush helpers, executable page permission helpers, crash save code, and CPU shutdown support.

## Integration Points
Pairs with `kexec_relocate.S` and with the file-loader-specific segment builders in `kexec_elf.c`, `kexec_image.c`, and `machine_kexec_file.c`.

## Risks
- The DTB must be found in the loaded image or the path aborts.
- The relocation stub must fit in one control page and be executable before use.
- Crash mode assumes all stale CPUs are stopped; warnings note reliability issues if that fails.

## Test/Build Signals
- Logs identifying the new kernel entry, FDT address, and hart ID are direct runtime signals.
- `set_memory_x()` on the control page is a key preparation step.
