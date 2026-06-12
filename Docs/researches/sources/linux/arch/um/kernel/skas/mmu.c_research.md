# Research: sources/linux/arch/um/kernel/skas/mmu.c

## Purpose
- Allocates, tracks, and tears down per-mm SKAS address-space context, including the child-tracking IRQ hook.

## Important APIs/Data Structures
- Notable file-scope state: `static struct list_head mm_list;`.

## Control Flow
- `init_new_context()` allocates per-mm SKAS state, creates the stub pages and tracking data, and links the mm onto the global list only after the host side is ready.
- `mm_sigchld_irq()` scans tracked contexts when a helper exits and forces fatal cleanup for dead mm helper processes.

## Dependencies
- Direct includes reference: `<linux/mm.h>`, `<linux/sched/signal.h>`, `<linux/slab.h>`, `<shared/irq_kern.h>`, `<asm/pgalloc.h>`, `<asm/sections.h>`, `<asm/mmu_context.h>`, `<as-layout.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 165 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
