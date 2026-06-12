# Research: sources/linux/arch/arm64/include/asm/kexec.h

## Purpose
Declares the arm64 kexec and crash-kernel ABI: address limits, control-page geometry, register capture helpers, and the architecture-specific payload carried in `struct kimage_arch`.

## Important APIs/Data Structures
Important interfaces are the `KEXEC_*_MEMORY_LIMIT` constants, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `crash_setup_regs()`, suspend/resume crash helpers, `cpu_soft_restart()`, `machine_kexec_post_load()`, `arch_kimage_file_post_load_cleanup()`, `load_other_segments()`, and `struct kimage_arch` fields such as `dtb`, `kern_reloc`, `el2_vectors`, `ttbr0`, `ttbr1`, and `t0sz`.

## Control Flow
The only executable logic here is `crash_setup_regs()`: if old register state is provided it copies it verbatim, otherwise inline assembly snapshots the live GPRs, SP, LR, a synthesized PSTATE, and a PC label into the panic-kernel register frame. The rest of the file gates optional helpers by `CONFIG_CRASH_DUMP`, `CONFIG_HIBERNATION`, `CONFIG_KEXEC_CORE`, and `CONFIG_KEXEC_FILE` so the generic kexec core can probe which arm64 hooks exist.

## Dependencies
Depends on `struct pt_regs`, `memcpy()`, architecture register names, and generic kexec types such as `struct kimage` and `struct kexec_file_ops`. The crash-suspend hooks are only meaningful when crash dumping and hibernation coexist.

## Integration Points
Integrated by the generic crash dump path, panic handling, hibernation code that must preserve crashkernel reservations, and the arm64 kexec file loader that assembles DTB, relocation, EL2, and translation-table state for the new kernel.

## Risks
Register layout and inline assembly correctness are critical because panic kernels trust this frame for backtraces and state recovery. A bad `kimage_arch` contract can also break EL2 handoff, DTB placement, or relocation during soft restart.

## Test/Build Signals
Useful signals are successful `CONFIG_KEXEC*` builds, crashkernel boot and panic-capture tests, hibernation cycles with crash dump support enabled, and kexec-file loading paths that exercise DTB and relocation cleanup hooks.
