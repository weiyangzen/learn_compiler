# Research: sources/linux/arch/mips/math-emu/dsemul.c

## Purpose
This file implements delay-slot emulation by synthesizing tiny user-executable frames when the kernel cannot realistically emulate an arbitrary instruction in software.

## Important APIs/Data Structures
Important pieces are `struct emuframe`, the per-mm emulation page at `STACK_TOP`, bitmap-managed frame allocation in `alloc_emuframe()` / `free_emuframe()`, lifecycle helpers `dsemul_thread_cleanup()` and `dsemul_thread_rollback()`, plus the entry/return pair `mips_dsemul()` and `do_dsemulret()`.

## Control Flow
A thread that needs delay-slot emulation allocates or reuses a frame slot, writes the original instruction plus a synthetic `BREAK_MATH` trap into user memory, records branch/continue PCs in the thread struct, and redirects EPC into the emulation page. Later cleanup either recognizes the synthetic break and advances to the continuation PC, or rolls back/freezes state when a signal, trap, or thread exit interrupts the sequence.

## Dependencies
This code depends on MIPS branch helpers, task/mm context fields, `access_process_vm()`, cache/TLB-safe user access routines, and the `BREAK_MATH` instruction encoding helpers. Visible compile-time dependencies include `<linux/err.h>`, `<linux/slab.h>`, `<linux/mm_types.h>`, `<linux/sched/task.h>`, `<asm/branch.h>`, `<asm/cacheflush.h>`, `<asm/fpu_emulator.h>`, `<asm/inst.h>`, ....

## Integration Points
This code plugs into the broader branch-delay and FPU-emulation exception machinery through `asm/fpu_emulator.h`, thread state fields such as `bd_emu_frame`, and mm-context bookkeeping for the per-process emulation page.

## Risks
The security-sensitive part is that the frame runs in user mode and can be forged or interrupted; the implementation therefore cannot trust that every `BRK_MEMU` corresponds to a live frame. Races around frame allocation, rollback after secondary traps, or failure to write the user frame correctly all collapse to `SIGBUS` or leaked emulation slots.

## Test/Build Signals
Build signals are successful compilation against MIPS task/mm context definitions and linkage into the FPU emulator path. Runtime signals include `ds_emul` and `errors` counters, correct post-branch resume behavior, and proper frame cleanup on signal delivery and thread teardown.
