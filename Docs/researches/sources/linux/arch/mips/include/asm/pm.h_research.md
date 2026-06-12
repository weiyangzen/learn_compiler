# Research: sources/linux/arch/mips/include/asm/pm.h

## Purpose
This header packages the MIPS suspend-to-RAM save and restore contract. It provides assembler macros for preserving minimal CPU context across suspend and a C-visible structure describing the early-restoration state kept in static storage.

## Important APIs/Data Structures
Assembler-side macros include `SUSPEND_SAVE_REGS`, `RESUME_RESTORE_REGS_RETURN`, `LA_STATIC_SUSPEND`, `SUSPEND_SAVE_STATIC`, `RESUME_RESTORE_STATIC`, `SUSPEND_CACHE_FLUSH`, `SUSPEND_SAVE`, and `RESUME_RESTORE_RETURN`. The C-facing structure is `struct mips_static_suspend_state`, which stores EVA segment controls when applicable plus the saved stack pointer.

## Control Flow
Suspend flow is staged. `SUSPEND_SAVE_REGS` allocates a `pt_regs`-shaped frame and saves callee-preserved GPRs plus `CP0_STATUS`. `SUSPEND_SAVE_STATIC` records the stack pointer and, under EVA, segment control registers into static data. `SUSPEND_CACHE_FLUSH` then calls `__flush_cache_all` so the saved state reaches RAM. Resume reverses that order: restore static state early enough to make memory accessible again, recover the saved stack pointer, reload preserved registers, and return through `jr ra`.

## Dependencies
Assembler paths depend on `asm-offsets.h`, `asm.h`, `mipsregs.h`, and `regdef.h`, along with trap-frame offsets such as `PT_R16` and static-state offsets such as `SSS_SP`. The macros also depend on EVA-specific CP0 segment control registers when `CONFIG_EVA` is set.

## Integration Points
Low-level suspend and resume assembly stubs use these macros to keep policy consistent. The split between stack-saved state and static global state lets resume code recover enough execution context before touching ordinary memory.

## Risks
This code is sensitive to ABI drift. If `pt_regs` offsets or `mips_static_suspend_state` layout change without matching assembly offset regeneration, resume will restore the wrong registers. EVA systems add extra risk because segment configuration must come back before any normal memory access.

## Test/Build Signals
Build signals come from successful assembly against current offset definitions. Runtime signals would be successful suspend/resume cycles, preserved callee-saved registers, and clean resume on EVA-enabled systems.
