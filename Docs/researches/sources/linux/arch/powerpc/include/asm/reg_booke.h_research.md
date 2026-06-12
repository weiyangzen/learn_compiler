# Research: sources/linux/arch/powerpc/include/asm/reg_booke.h

## Purpose
Extends the generic PowerPC register catalog with Book E and Book3E-specific MSR bits, SPR numbers, debug/TLB/cache/timer fields, and a few helper macros used by Book E exception, MMU, and debug code.

## Important APIs/data structures
Key definitions include Book E MSR bits (`MSR_GS`, `MSR_SPE`, `MSR_CM`, `MSR_KERNEL`, `MSR_USER*`), a large `SPRN_*` namespace for IVOR, MAS, TLB, debug, timer, cache, and guest-state registers, and detailed masks for `MCSR`, `DBSR`, `DBCR0`/`DBCR1`/`DBCR2`, `ESR`, `TCR`, and `TSR`. The file also exports helper macros like `dbcr_dac()`, `dbcr_iac_range()`, the Book E thread-management register encodings, inline `mftmr()`/`mttmr()` accessors, and `global_dbcr0[]`.

## Control flow
This header is definition-heavy, but it shapes control flow elsewhere by giving exception handlers, debug code, and MMU/TLB code the exact fields they must read or program. Config guards split behavior for e500, 44x, and 64-bit Book3E variants, so the same symbol families describe slightly different hardware capabilities depending on the build.

## Dependencies
It is a kernel-only supplement that assumes `reg.h` has already provided generic mask helpers and base MSR meanings. Many consumers also rely on architecture-specific assembly helpers or thread-state structures that interpret these fields.

## Integration points
The header is central to Book E exception vectors, critical/debug/machine-check handling, MMU assist register management, watchpoint configuration, watchdog/decrementer timers, cache control, guest-state virtualization support, and thread-management control. `processor.h`, probes, and low-level entry code all depend on these definitions for Book E systems.

## Risks
Book E cores reuse names with variant-specific semantics, and this file encodes many such differences in macros rather than types. A caller can therefore compile successfully while programming the wrong field for a given core family, especially in debug, timer, or TLB-management paths where the consequences are immediate.

## Test/build signals
Build coverage comes from Book E, Book3E 64-bit, e500, and 44x kernel configurations all compiling their low-level code against this header. Runtime confidence requires correct exception-vector setup, TLB manipulation, debug-event reporting, timer interrupts, and cache-control behavior on the relevant embedded PowerPC cores.
