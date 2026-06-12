# Research: sources/linux/arch/riscv/kernel/kexec_relocate.S

## Purpose
Provides the relocation and direct-jump assembly used by RISC-V `kexec` to transfer control to a new kernel image.

## Important APIs/Data Structures
- `riscv_kexec_relocate` and `riscv_kexec_norelocate`.
- Exported size symbol `riscv_kexec_relocate_size`.
- Consumes `kimage` indirection entries marked as destination, indirection, done, and source records.

## Control Flow
`riscv_kexec_relocate` disables interrupts, computes a physical trap-vector landing pad for the point where SATP is switched off, then walks the indirection list. Destination entries update the current target address, indirection entries change the entry-list pointer after switching to bare addressing, source entries copy a full page word by word to the current destination, and a done entry prepares hart/FDT/jump arguments, clears architected registers/CSRs as much as practical, executes `fence.i`, and jumps to the new kernel entry. `riscv_kexec_norelocate` is the crash-kernel variant that skips page copying and switches to physical addressing with `CSR_STVEC` pointing at the crash kernel entry.

## Dependencies
Depends on page size constants, CSR definitions, kernel-provided relocation list semantics, and the higher-level machine kexec code that copies this routine into executable control memory.

## Integration Points
`machine_kexec.c` copies `riscv_kexec_relocate` into the control code page and invokes either it or `riscv_kexec_norelocate` depending on crash-vs-normal kexec.

## Risks
- This is execution-after-shutdown code with MMU transitions and physical-address assumptions; even minor bugs are fatal and hard to debug.
- Register/CSR scrubbing must not destroy required handoff arguments before the final jump.

## Test/Build Signals
- `riscv_kexec_relocate_size` is used as a build/runtime sanity signal when copying the relocation stub.
