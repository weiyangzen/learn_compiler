# Research: sources/linux/arch/sparc/include/asm/percpu_64.h

## Purpose
The 64-bit SPARC per-CPU header that binds percpu addressing to the trap block and the dedicated local offset register.

## Important APIs/Data Structures
- Key macros/constants: `__per_cpu_offset`, `per_cpu_offset`, `__my_cpu_offset`.
- Exported or inline entry points: `asm`.

## Control Flow
Control flow is almost entirely inherited from the generic header being included. This file exists so SPARC can opt into that flow while still reserving space for local constants or overrides.

## Dependencies
- Direct includes: `<linux/compiler.h>`, `<asm/trap_block.h>`, `<asm-generic/percpu.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface.
