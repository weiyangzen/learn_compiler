# Research: sources/linux/arch/powerpc/kernel/head_book3s_32.S

## Purpose
This file provides early boot, relocation, exception entry, TLB-miss handling, BAT/hash-table setup, and SMP secondary startup for 32-bit Book3S PowerPC systems. It is the main low-level startup file for classic 6xx/7xx/74xx/603/604-style kernels.

## Important APIs/data structures
- Boot/startup symbols: `_start`, `__start`, `start_here`, `relocate_kernel`, `copy_and_flush`.
- MMU helpers: `early_hash_table`, `load_up_mmu`, `load_segment_registers`, `clear_bats`, `update_bats`, `flush_tlbs`, `mmu_off`, `initial_bats`.
- TLB miss paths: `InstructionTLBMiss`, `DataLoadTLBMiss`, `DataStoreTLBMiss`, `hash_page_dsi`, `hash_page_isi`, `fast_hash_page_return`.
- SMP symbols: `__secondary_hold`, `__secondary_start`, `__secondary_start_mpc86xx`, `__secondary_start_pmac_0`.
- Exception labels for common traps plus Altivec/perf handlers.
- BAT loader macro: `LOAD_BAT`.

## Control flow
- `__start` handles OF/BootX/PReP entry differences, runs `early_init`, turns MMU off, clears existing BAT/TLB state, builds initial BAT and segment-register context, initializes per-CPU idle state, and relocates the kernel if it is not already at `PHYSICAL_START`.
- `turn_on_mmu` re-enters at `start_here`, where the initial task/thread/stack is established and `machine_init`, `MMU_init`, and hardware patching complete before the final `start_kernel` handoff.
- Standard exception vectors use macros from `head_32.h` and dispatch into C handlers such as `do_IRQ`, `do_page_fault`, `program_check_exception`, and `timer_interrupt`.
- For 603/604-style processors, assembly TLB miss handlers perform fast page-table lookups and write the hardware TLB directly, with fallback to access/data storage handlers on invalid mappings.
- Hash-table assist handlers `hash_page_dsi` and `hash_page_isi` bridge to the C-side `hash_page` helper on MMU variants that use HPTEs.
- `relocate_kernel` copies the kernel to `PHYSICAL_START` using `copy_and_flush`, then resumes normal MMU-on startup.
- Secondary CPU paths restore CPU setup, initialize idle state, install stack/thread/MMU context, and enter `start_secondary`.
- BAT and segment-register helpers are reused during boot and later BAT updates.

## Dependencies
- Shared 32-bit bootstrap macros from `head_32.h`.
- PowerPC MMU/register headers including `asm/mmu.h`, `asm/reg.h`, `asm/feature-fixups.h`, `asm/kvm_book3s_asm.h`.
- External code: `early_init`, `machine_init`, `MMU_init`, `MMU_init_hw_patch`, `hash_page`, `do_page_fault`, `load_up_altivec`, `start_kernel`, `start_secondary`.
- Optional inclusion of `../kvm/book3s_rmhandlers.S`.

## Integration points
- Adapts multiple firmware/bootloader entry styles into a common kernel start flow.
- Programs BATs, SDR1, segment registers, and TLB state that the rest of the kernel assumes are correct.
- Connects exception vectors to generic PowerPC trap handlers.
- Supplies SMP holding-pen and secondary startup entry points used by platform code.

## Risks
- This file spans many platform variants and MMU models; build-time conditionals can make rarely used paths stale.
- TLB miss assembly for 603/604 and hash-page fast paths depend on exact PTE and register semantics.
- Relocation and BAT setup bugs can appear only on specific firmware or physical load addresses.
- SMP secondary paths rely on delicate handoff between physical and virtual contexts.

## Test/build signals
- Major config gates include `CONFIG_PPC_PMAC`, `CONFIG_SMP`, `CONFIG_PPC_BOOK3S_604`, `CONFIG_ALTIVEC`, `CONFIG_VMAP_STACK`, `CONFIG_KVM_BOOK3S_HANDLER`, and early debug options.
- Validation is primarily architecture boot success across multiple 32-bit Book3S platforms, plus working TLB miss/page-fault handling and SMP bring-up.
- No direct self-tests exist here; boot and exception-path coverage are the signal.
