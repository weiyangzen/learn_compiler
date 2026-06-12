# Research: sources/linux/arch/mips/kernel/relocate_kernel.S

## Purpose
This assembly file is the kexec relocation stub for MIPS. It copies the replacement kernel image into place according to the indirection page and then jumps into the new kernel, with SMP support for secondary CPUs waiting on relocation completion.

## Important APIs/data structures
- `relocate_new_kernel`: primary relocation stub.
- `kexec_smp_wait`: secondary-CPU waiting path under SMP.
- Exported data objects: `kexec_args`, `secondary_kexec_args`, `kexec_start_address`, `kexec_indirection_page`, `kexec_flag`, `relocate_new_kernel_size`.
- It interprets tagged indirection entries for destination pages, source pages, next indirection pages, and done markers.

## Control flow
`relocate_new_kernel` loads the saved kernel arguments and the current indirection page pointer, then iterates over tagged entries. Destination tags set the current copy target, indirection tags switch to another indirection page, source tags copy an entire page word-by-word to the current destination, and a done tag ends the loop. On SMP builds it clears `kexec_flag` to release other CPUs, flushes execution state as needed, and jumps to `kexec_start_address`. Secondary CPUs spin in `kexec_smp_wait` until `kexec_flag` becomes zero, then perform a final sync and jump to the same start address.

## Dependencies
The file depends on kexec-prepared data objects, page size and pointer-size constants, and optional CPU-specific cache-sync behavior such as the Octeon `synci` sequence. It also uses the kernel entry-init include for platform setup conventions.

## Integration points
It is used by the MIPS kexec path as the final in-memory trampoline between the old kernel and the new one. The exported symbols are populated by higher-level kexec code before the stub runs.

## Risks
This code runs after normal kernel services are effectively gone, so any mistake is fatal. The indirection-tag protocol, relocation-copy loop, and SMP release signaling must all match the higher-level kexec setup exactly.

## Test/build signals
The clearest runtime signal is successful kexec or kdump boot into the replacement kernel, including on SMP systems. Build signals are successful assembly and correct symbol export for the surrounding kexec code to patch and invoke.
