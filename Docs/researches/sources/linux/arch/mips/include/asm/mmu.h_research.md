# Research: sources/linux/arch/mips/include/asm/mmu.h

## Purpose
This header defines `mm_context_t`, the MIPS per-address-space context payload embedded in each `mm_struct`. It carries ASID/MMID state, VDSO mapping state, and bookkeeping for branch-delay emulation frames.

## Important APIs/data structures
- `mm_context_t` with:
  - `union { u64 asid[NR_CPUS]; atomic64_t mmid; }`
  - `void *vdso`
  - `spinlock_t bd_emupage_lock`
  - `unsigned long *bd_emupage_allocmap`
  - `wait_queue_head_t bd_emupage_queue`

## Control flow
The structure itself has no behavior. Its fields are used by:
1. MMU context management to store per-CPU ASIDs or global MMIDs.
2. VDSO setup code to track the VDSO mapping.
3. Delay-slot/FP branch emulation support to allocate and wait for emulation frames.

## Dependencies
- Includes `<linux/atomic.h>`, `<linux/spinlock.h>`, and `<linux/wait.h>`.
- Depends on `NR_CPUS`.

## Integration points
- Consumed directly by `mmu_context.h` and other MMU-management code.
- The emulation fields integrate with `dsemul` cleanup and any user-space emulation frame allocation paths.

## Risks
- The union means MMID and per-CPU ASID modes are mutually exclusive and must be interpreted consistently with CPU capabilities.
- Incorrect locking around `bd_emupage_allocmap` would create rare emulation-frame races.

## Test/build signals
- Build signal is successful embedding in `mm_struct` and use by MMU context code.
- Runtime signals include correct ASID/MMID tracking, VDSO mapping, and stable branch-delay emulation support.
