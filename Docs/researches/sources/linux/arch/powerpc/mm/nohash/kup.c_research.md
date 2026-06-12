# Research: sources/linux/arch/powerpc/mm/nohash/kup.c

## Purpose
Provides nohash/BookE setup for Kernel Userspace Access Protection (KUAP).

## Important APIs and Data Structures
- The only exported behavior is `setup_kuap(bool disabled)`.
- It updates the global CPU feature set through `cur_cpu_spec->mmu_features` and calls `prevent_user_access(KUAP_READ_WRITE)` when KUAP is enabled.

## Control Flow
If KUAP support is compiled and the caller requests it disabled, the boot CPU clears `MMU_FTR_KUAP` from the CPU feature mask. Otherwise it logs activation and programs the hardware state to prevent user access by default.

## Dependencies
Depends on PowerPC KUP primitives, CPU feature metadata, SMP boot-CPU identification, and printk/export infrastructure.

## Integration Points
This function is called by shared `setup_kup()` in `init-common.c` during MM bring-up on nohash systems. It is the architecture hook that turns the generic early-policy flag into concrete CPU state.

## Risks
Because it mutates the global CPU feature mask only on the boot CPU, the sequencing with secondary CPU bring-up matters. Mis-ordering could leave the kernel believing KUAP is present or absent inconsistently across CPUs.

## Test and Build Signals
Built only under `CONFIG_PPC_KUAP` and added to the nohash object list unconditionally through the local `Makefile`. The runtime log line is the simplest visible signal.
