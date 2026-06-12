# Research: sources/linux/arch/arm64/include/asm/proc-fns.h

## Purpose
This header declares low-level CPU suspend/idle/resume assembly entry points used by arm64 power-management and CPU-state code.

## Important APIs/data structures
It forward-declares `struct cpu_suspend_ctx` and exports `cpu_do_idle()`, `cpu_do_suspend(struct cpu_suspend_ctx *ptr)`, and `cpu_do_resume(phys_addr_t ptr, u64 idmap_ttbr)`.

## Control flow
There is no executable flow in the header itself. The header’s role is to expose the assembly helpers that C code calls when dropping into idle, saving CPU state for suspend, or resuming with an idmap TTBR.

## Dependencies
It depends on `asm/page.h` and `asm/memory.h` for `phys_addr_t` and address-space types. The declarations are guarded so they only exist in C, not assembly.

## Integration points
`asm/suspend.h` and arm64 power-management code rely on these declarations. `asm/pgtable.h` includes this header because resume/idmap transitions are tightly coupled to page-table state during early or low-level MM changes.

## Risks
The ABI between these declarations and the corresponding assembly implementations must stay perfectly synchronized. Mismatched structure layout or argument ordering would only fail at runtime, often during suspend/resume paths where debugging is difficult.

## Test/build signals
Validation is mostly link-time and runtime: successful suspend/hibernate/idle transitions prove the declarations match the implementations. There are no direct assertions in the header.
