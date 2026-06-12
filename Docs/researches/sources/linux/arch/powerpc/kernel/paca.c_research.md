# Research: sources/linux/arch/powerpc/kernel/paca.c

## Purpose
Manages allocation and initialization of the PowerPC per-CPU area (`paca`) and related low-level per-CPU side structures such as `lppaca` and SLB shadow state. This is foundational boot code because many later assembly and interrupt paths assume PACA pointers already exist.

## Important APIs/Data Structures
The main global is `struct paca_struct **paca_ptrs`. Key helpers are `alloc_paca_data`, optional `alloc_shared_lppaca`, `new_lppaca`, `new_slb_shadow`, `initialise_paca`, `setup_paca`, `allocate_paca_ptrs`, `allocate_paca`, `free_unused_pacas`, and `copy_mm_to_paca`. Important coupled structures are `struct paca_struct`, `struct lppaca`, and `struct slb_shadow`.

## Control Flow
Boot allocation starts with `allocate_paca_ptrs`, which reserves the PACA pointer array. `allocate_paca` then computes the real-mode-safe allocation limit, allocates one `paca_struct`, initializes architectural defaults in `initialise_paca`, and optionally attaches a pSeries `lppaca` and hash-MMU SLB shadow. `setup_paca` installs the active PACA pointer into `r13`/SPRGs for the current CPU so low-level assembly can find it. After CPU discovery stabilizes, `free_unused_pacas` trims the pointer-array allocation and frees an unnecessary boot-CPU SLB shadow if radix mode ended up active.

## Dependencies
Depends on memblock early allocation, NUMA early CPU-to-node mapping, PACA and LPPACA structure definitions, MMU mode detection, pSeries secure-guest page sharing, PACA-related SPR usage, and optional hash-MMU slice metadata copying.

## Integration Points
This file underpins nearly every low-level PowerPC subsystem that reads the PACA from `r13` or SPRG state, including interrupts, kexec, MCE logging, module stubs, and KVM guest-state checks. It also integrates with pSeries ultravisor sharing rules for `lppaca` pages and with hash-MMU context propagation through `copy_mm_to_paca`.

## Risks
PACA allocation must satisfy real-mode access constraints, so wrong placement can create faults in contexts where the kernel cannot recover. The code also runs before full CPU topology and MMU state are finalized, which is why it has special cases for the boot CPU and a cleanup pass afterward; mistakes there can leak unusable early allocations or install the wrong per-CPU metadata.

## Test/Build Signals
Build signals come from `CONFIG_PPC_PSERIES`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_PPC_BOOK3E_64`, and `CONFIG_PPC_KERNEL_PCREL` branches inside initialization. Runtime evidence includes successful early boot, correct PACA access from assembly, valid per-CPU MCE and kexec fields, and correct SLB-slice propagation on hash-MMU systems. Failures typically produce very early boot crashes or impossible-to-debug per-CPU state corruption.
