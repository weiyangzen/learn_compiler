# Research: sources/linux/arch/powerpc/include/asm/reg.h

## Purpose
Acts as the central PowerPC register-definition catalog, collecting machine-state bit assignments, exception and facility status bits, and special-purpose-register numbers used throughout low-level C and assembly code.

## Important APIs/data structures
The file defines MSR bit positions and masks, transactional-memory helpers (`MSR_TS_*`, `MSR_TM_*`), default kernel/user MSR compositions, CR0 bits, power-management fields such as `PSSCR_*`, floating-point status bits (`FPSCR_*`), SPE status bits, and a very large `SPRN_*` namespace for architected registers. It also includes detailed fault-status fields like `DSISR_*`, debug and breakpoint register masks, and other facility-specific constants used by exception, MMU, perf, and low-level runtime code.

## Control flow
This header is macro-only; code elsewhere reads and writes hardware registers or inspects saved state using the masks and constants defined here. Config guards pull in BookE-specific extensions and alter the meaning or availability of some definitions, which lets generic PowerPC code branch on architecture family while reusing a common symbol namespace.

## Dependencies
It is a kernel-only header and depends on architecture config symbols, `asm/asm-const.h` conventions, and BookE supplement headers when enabled. Many out-of-line users pair these constants with inline asm helpers, SPR accessors, exception handlers, and MMU code.

## Integration points
Nearly every low-level PowerPC subsystem uses this file: exception entry, ptrace, probes, idle/power management, TM, debug facilities, MMU fault handling, perf, and assembly glue. It is also the shared source of truth for register names used across both C and assembly headers.

## Risks
The surface area is huge and includes many aliases or variant-specific meanings for the same conceptual field, so incorrect reuse across CPU families is easy. Because these constants feed direct hardware programming and exception decoding, even small mistakes can break boot, fault handling, or debugging in ways that are hard to localize.

## Test/build signals
Build coverage is extremely broad because most PowerPC low-level code includes this header either directly or indirectly. Runtime confidence comes from correct exception decoding, register programming, power-management transitions, and debug/MMU behavior across the supported PowerPC families.
