# Research: sources/linux/arch/powerpc/kernel/head_8xx.S

## Purpose
This file implements the 8xx-specific early boot, exception vectors, software TLB miss handling, and special fault workarounds for MPC8xx PowerPC processors. It is the low-level bridge from bootloader state into the generic kernel for a CPU family with distinct MMU and debug behavior.

## Important APIs/data structures
- Boot and handoff symbols: `_start`, `__start`, `start_here`, `initial_mmu`, `mmu_pin_tlb`.
- Exception entry macros from `head_32.h`: `EXCEPTION`, `START_EXCEPTION`, `EXCEPTION_PROLOG`, `SYSCALL_ENTRY`.
- Performance/debug counters: `itlb_miss_counter`, `dtlb_miss_counter`, `instruction_counter`.
- TLB miss/error labels: `InstructionTLBMiss`, `DataStoreTLBMiss`, `InstructionTLBError`, `DataTLBError`.
- Fault fixup helpers: `FixupPGD`, `FixupDAR`, `DARFixed`.
- Processor-specific constants/macros: `RPN_PATTERN`, `INVALIDATE_ADJACENT_PAGES_CPU15`, `PAGE_SHIFT_512K`, `PAGE_SHIFT_8M`.

## Control flow
- `__start` saves the device-tree pointer and immediately calls `initial_mmu` to create the initial 1:1 mappings needed before broader setup.
- `turn_on_mmu` enables translation and jumps to `start_here`, where the initial task/thread/stack and `M_TWB` page-table base are installed.
- `early_init`, `machine_init`, and `MMU_init` are called before the code temporarily returns to unmapped execution, clears initial mappings, and finally re-enters with the kernel’s real MMU state.
- Standard exceptions branch into generic C handlers like `system_reset_exception`, `machine_check_exception`, `do_IRQ`, `alignment_exception`, `program_check_exception`, `timer_interrupt`, and `do_page_fault`.
- 8xx instruction/data TLB miss handlers perform software page-table walks, synthesize hardware TLB encodings from Linux PTEs, and return directly with `rfi`.
- Error handlers escalate impossible or invalid mappings into the heavier page-fault path. `FixupPGD` repairs missing first-level entries for kernel mappings.
- `FixupDAR` decodes buggy `dcbx`/`dcbi`-class instructions to reconstruct the effective address when hardware tags `DAR` with `RPN_PATTERN`.
- `initial_mmu` clears old entries, sets MMU protection state, creates bootstrap 8MB mappings, enables caches, and configures debug behavior.
- `mmu_pin_tlb` optionally pins text/data/IMMR mappings when the corresponding config options are enabled.

## Dependencies
- Boot/exception macro headers: `head_32.h`, `asm/interrupt.h`, `asm/code-patching-asm.h`.
- MMU/register definitions from `asm/mmu.h`, `asm/page.h`, `asm/processor.h`.
- External C handlers: `early_init`, `machine_init`, `MMU_init`, `do_page_fault`, `do_break`, `do_IRQ`, `timer_interrupt`.

## Integration points
- Consumes the 8xx boot register ABI for board info, initrd, and command line.
- Populates the processor’s software-managed TLBs directly from Linux page tables.
- Integrates with perf-style counters via patch sites in miss/trace handlers.
- Feeds generic kernel init by constructing the initial `init_task` context and branching to `start_kernel`.

## Risks
- The 8xx MMU path is highly CPU-specific; errors in TLB encoding or software tablewalk logic can fail before normal debugging is available.
- `FixupDAR` contains instruction decoding and register reconstruction logic that is brittle and difficult to validate exhaustively.
- Pin-TLB configurations materially change mapping behavior and can hide or create faults absent in the default path.
- Cache and MMU setup are interleaved early, so ordering bugs can create non-obvious failures.

## Test/build signals
- Key build gates are `CONFIG_PERF_EVENTS`, `CONFIG_8xx_CPU15`, `CONFIG_VMAP_STACK`, and `CONFIG_PIN_TLB*`.
- Runtime signals are successful 8xx boot, working exception handling, page faults, and any perf instrumentation that depends on miss counters.
- There are no local tests; verification depends on architecture boot coverage and fault-path exercise.
