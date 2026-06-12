# Research: sources/linux/arch/xtensa/boot/boot-elf/bootstrap.S

## Purpose
Implements the Xtensa ELF bootstrap entry sequence that relocates or copies image state before jumping into the kernel.

## Important APIs/Data Structures
- Important assembly labels include `_ResetVector`, `_bootparam`, `_SetupMMU`, `reset`.

## Control Flow
- Control flow is label-driven in assembly, with notable handoff points such as `_ResetVector`, `_bootparam`, `_SetupMMU`, `reset`.

## Dependencies
- Direct header dependencies: `asm/bootparam.h`, `asm/initialize_mmu.h`, `asm/vectors.h`, `linux/linkage.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_PARSE_BOOTPARAM`, `CONFIG_INITIALIZE_XTENSA_MMU_INSIDE_VMLINUX`, `CONFIG_KERNEL_LOAD_ADDRESS`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.
- Concrete entry points or labels in this file form the runtime handoff surface for neighboring architecture code.

## Risks
- Low-level assembly or inline assembly makes correctness sensitive to calling convention, register usage, and exact processor-state assumptions.
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/bootparam.h`, `asm/initialize_mmu.h`, `asm/vectors.h`, `linux/linkage.h`.
- Assembler coverage is tied to the build targets that include this file; labels such as `_ResetVector`, `_bootparam`, `_SetupMMU`, `reset` must assemble and link correctly.
- Configuration sensitivity is visible through `CONFIG_PARSE_BOOTPARAM`, `CONFIG_INITIALIZE_XTENSA_MMU_INSIDE_VMLINUX`, `CONFIG_KERNEL_LOAD_ADDRESS`.
