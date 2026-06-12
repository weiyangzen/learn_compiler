# Research: sources/linux/arch/x86/include/asm/page_64_types.h

## Purpose
Defines the x86-64 memory-layout constants and stack/IST sizing rules that the rest of the architecture code treats as the canonical 64-bit page-layout contract.

## Important APIs/Data Structures
- `THREAD_SIZE_ORDER`, `EXCEPTION_STACK_ORDER`, and `IRQ_STACK_ORDER` grow when `CONFIG_KASAN` is enabled, so low-level stacks match sanitization overhead.
- The IST indices (`IST_INDEX_DF`, `IST_INDEX_NMI`, `IST_INDEX_DB`, `IST_INDEX_MCE`, `IST_INDEX_VC`) are the fixed ABI between this header and TSS/entry code.
- `__PAGE_OFFSET_BASE_L4` and `__PAGE_OFFSET_BASE_L5` encode the two supported kernel direct-map bases, while `__PAGE_OFFSET` becomes the runtime variable `page_offset_base`.
- `TASK_SIZE`, `TASK_SIZE_LOW`, and `TASK_SIZE_OF()` depend on both `TIF_ADDR32` and `task_size_max()`, so 32-bit compat tasks and LA57-aware native tasks share one interface.

## Control Flow
Most decisions are compile-time, but two runtime branches matter: `pgtable_l5_enabled()` chooses the virtual-address width, and task-size macros branch on thread flags to decide whether a task sees the IA32 or native address window.

## Dependencies
- Includes: `<asm/kaslr.h>`.
- Configuration gates visible in this header: `CONFIG_KASAN`, `CONFIG_RANDOMIZE_BASE`.

## Integration Points
- Feeds common x86 page and pgtable headers with the runtime-adjusted page-offset base and virtual-address-width contract.
- Consumed by entry, TSS, and memory-map code that must agree on stack sizes and reserved high-half regions.

## Risks
- Offsets here are globally visible invariants: overlapping reserved regions can break PTI, modules, hypervisor slots, or fixmap assumptions.
- Changing stack orders without corresponding entry/TSS updates can cause silent stack overruns in debug or exception-heavy paths.

## Test/Build Signals
- Coverage should include `CONFIG_KASAN`, `CONFIG_RANDOMIZE_BASE`, compat tasks, and both 4-level and 5-level paging kernels.
- Bad values usually surface as impossible mmap ceilings, broken module placement, or early exception-stack failures.
