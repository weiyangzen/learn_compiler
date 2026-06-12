# Research: sources/linux/arch/sparc/power/hibernate.c

## Purpose
Provides the small C-side SPARC64 hibernation hooks for excluding no-save pages and preserving processor state around suspend and resume.

## Important APIs/Data Structures
- Global state: `saved_context`.
- Entry points: `pfn_is_nosave()`, `save_processor_state()`, and `restore_processor_state()`.

## Control Flow
- `pfn_is_nosave()` compares a PFN against the linker-provided `__nosave` section boundaries.
- `save_processor_state()` clears and saves FPU state before the image is taken.
- `restore_processor_state()` reprograms the TSB context for the current active `mm_struct` after resume.

## Dependencies
- Depends on hibernation headers, linker section symbols, VIS/FPU save helpers, and TLB or TSB context-switch support.

## Integration Points
- Complements the heavy resume logic in `hibernate_asm.S` by supplying the arch hooks expected by the generic suspend core.

## Risks
- The file is short but sits at the handoff between generic suspend code and assembly resume; wrong section bounds or missed context restore would break wakeup reliability.

## Test/Build Signals
- Build signal is correct resolution of `__nosave_*` and TSB context helpers.
- Runtime signals are successful suspend image creation and correct MMU state after resume.
