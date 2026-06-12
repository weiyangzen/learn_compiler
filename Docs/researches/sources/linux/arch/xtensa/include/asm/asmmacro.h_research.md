# Research: sources/linux/arch/xtensa/include/asm/asmmacro.h

## Purpose
Defines reusable Xtensa assembly macros for register save/restore, interrupt state, and low-level control sequences.

## Important APIs/Data Structures
- Important macros/constants include `_XTENSA_ASMMACRO_H`, `EX`, `KABI_W`, `KABI_C0`, `XTENSA_FRAME_SIZE_RESERVE`, `XTENSA_SPILL_STACK_RESERVE`, `abi_entry`, `abi_entry_default`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `ABI`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/export.h`, `asm/core.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- The main risk is architecture-specific behavior that is difficult to exercise without the matching toolchain, configuration, and hardware or hypervisor environment.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/export.h`, `asm/core.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_ASMMACRO_H`, `EX`, `KABI_W`, `KABI_C0`, `XTENSA_FRAME_SIZE_RESERVE`.
