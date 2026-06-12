# Research: sources/linux/arch/xtensa/boot/boot-redboot/bootstrap.S

## Purpose
Implements the RedBoot bootstrap path, including decompression, relocation, and board handoff for Xtensa kernels.

## Important APIs/Data Structures
- Important assembly labels include `__start`, `__start_a0`, `_start`, `_reloc`, `avail_ram`, `end_avail`.
- Important macros/constants include `STACK_SIZE`, `HEAP_SIZE`.

## Control Flow
- Control flow is label-driven in assembly, with notable handoff points such as `__start`, `__start_a0`, `_start`, `_reloc`, `avail_ram`, `end_avail`.
- The implementation also relies on macro-style helpers such as `HEAP_SIZE`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `asm/core.h`, `asm/regs.h`, `asm/asmmacro.h`, `asm/cacheasm.h`, `asm/processor.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.
- Concrete entry points or labels in this file form the runtime handoff surface for neighboring architecture code.

## Risks
- Low-level assembly or inline assembly makes correctness sensitive to calling convention, register usage, and exact processor-state assumptions.
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/core.h`, `asm/regs.h`, `asm/asmmacro.h`, `asm/cacheasm.h`, `asm/processor.h`.
- Assembler coverage is tied to the build targets that include this file; labels such as `__start`, `__start_a0`, `_start`, `_reloc`, `avail_ram` must assemble and link correctly.
- Compile-time behavior is steered by local macros such as `STACK_SIZE`, `HEAP_SIZE`.
