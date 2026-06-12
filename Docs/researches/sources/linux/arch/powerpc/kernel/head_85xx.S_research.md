# Research: sources/linux/arch/powerpc/kernel/head_85xx.S

## Purpose
This file is the early boot and exception-entry implementation for 85xx Book-E PowerPC kernels. It brings the boot CPU from loader state into kernel state, builds the first MMU mappings, installs IVOR exception vectors, handles early TLB misses in assembly, and provides secondary CPU bring-up plus relocation helpers for relocatable/KASLR-aware boots.

## Important APIs/data structures
- Global entry symbols: `_start`, `_stext`, `__early_start`, `__secondary_start`.
- Exception labels/macros from `head_booke.h`: `EXCEPTION`, `CRITICAL_EXCEPTION`, `MCHECK_EXCEPTION`, `DEBUG_DEBUG_EXCEPTION`, `DEBUG_CRIT_EXCEPTION`, `SYSCALL_ENTRY`.
- Early helpers: `get_phys_addr`, `create_kaslr_tlb_entry`, `reloc_kernel_entry`, `switch_to_as1`, `restore_to_as0`.
- TLB miss flow helpers: `FIND_PTE`, `finish_tlb_load`, `tlb_write_entry`.
- CPU-specific vector setup: `__setup_e500_ivors`, `__setup_e500mc_ivors`, `__setup_ehv_ivors`.
- Optional SPE support: `load_up_spe`, `__giveup_spe`, `KernelSPE`.

## Control flow
- `_start` preserves boot arguments, optionally resolves runtime-vs-physical relocation, and may call `relocate`/`relocate_init` when `CONFIG_RELOCATABLE` is enabled.
- `__early_start` and the included `85xx_entry_mapping.S` establish the minimum entry mapping that allows the kernel to proceed safely before the final MMU setup exists.
- `set_ivor` programs IVOR registers and `IVPR`, initializes debug defaults, and branches either into secondary-CPU startup or the boot CPU path.
- The boot CPU path sets up `init_task`, the initial stack, runs `early_init`, `machine_init`, `MMU_init`, installs Abatron debugger PTE pointers, then enters `start_kernel` via `SRR0/SRR1` + `rfi`.
- `interrupt_base` contains the full Book-E vector table. Common traps delegate into C handlers like `do_page_fault`, `do_IRQ`, `timer_interrupt`, `program_check_exception`, and performance/debug handlers.
- `DataTLBError` and `InstructionTLBError` do fast page-table walks in assembly. Successful lookups fall into `finish_tlb_load`, which constructs MAS registers and executes `tlbwe`; failures branch back into the heavier page-fault handlers.
- `__secondary_start` rebuilds per-CPU mapping state, restores address-space 0, acknowledges the holding pen, initializes CPU-local stack/thread state, and enters `start_secondary`.
- `switch_to_as1` and `restore_to_as0` create temporary duplicated TLB entries to relocate safely between address spaces during KASLR/dynamic memstart flows.

## Dependencies
- Linux and PowerPC boot headers: `linux/init.h`, `linux/pgtable.h`, `asm/mmu.h`, `asm/thread_info.h`, `asm/feature-fixups.h`.
- Local macro layer: `head_booke.h`.
- Included entry-mapping implementation: `85xx_entry_mapping.S`.
- C/assembly handlers defined elsewhere: `early_init`, `machine_init`, `MMU_init`, `do_page_fault`, `do_IRQ`, `timer_interrupt`, `performance_monitor_exception`, `start_kernel`, `start_secondary`.

## Integration points
- Consumes bootloader-provided register convention and optional device-tree pointer.
- Programs the processor’s IVOR/IVPR exception routing and MAS/TLB state used by the rest of the kernel.
- Hands off into generic kernel init after architecture-specific low-level setup.
- Coordinates with SMP bring-up code through `boot_cpuid`, `secondary_current`, `call_setup_cpu`, and `start_secondary`.
- Supports KVM Book-E HV hooks via `DO_KVM` and the embedded-hypervisor IVOR setup helpers.

## Risks
- The file mixes relocation, exception entry, and TLB programming; small register-save mistakes can break boot or create unrecoverable exception recursion.
- Fast TLB miss handlers depend on exact page-table bit interpretation; mismatches with C-side MMU definitions would silently corrupt mappings.
- Secondary CPU startup assumes shared symbols and per-CPU state are initialized in the right order.
- Optional paths for SPE, KVM HV, huge pages, 64-bit physical addresses, and relocatable kernels make configuration-specific regressions plausible.

## Test/build signals
- Build-time signals are mainly `CONFIG_RELOCATABLE`, `CONFIG_SMP`, `CONFIG_SPE`, `CONFIG_PPC_E500`, `CONFIG_PPC_E500MC`, `CONFIG_KVM_BOOKE_HV`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_PHYS_64BIT`.
- Successful boots on 85xx/e500 class systems, including secondary CPU online and exception delivery, are the primary runtime validation.
- TLB miss paths, debug/SPE traps, and relocation helpers need architecture boot/runtime coverage; there are no self-tests in this file.
