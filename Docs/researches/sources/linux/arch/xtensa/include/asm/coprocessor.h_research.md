# Research: sources/linux/arch/xtensa/include/asm/coprocessor.h

## Purpose
Defines Xtensa coprocessor save/restore metadata and control helpers.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `__attribute__`, `coprocessor_flush`, `coprocessor_release_all`, `coprocessor_flush_all`, `coprocessor_flush_release_all`, `local_coprocessors_flush_release_all`.
- Important data structures mentioned here include `struct thread_info`.
- Important macros/constants include `_XTENSA_COPROCESSOR_H`, `_SELECT`, `XTENSA_HAVE_COPROCESSOR`, `XTENSA_HAVE_COPROCESSORS`, `XTENSA_HAVE_IO_PORT`, `XTENSA_HAVE_IO_PORTS`, `XCHAL_SA_REG`, `__REG0`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `XTENSA_HAVE_COPROCESSOR`, `XTENSA_HAVE_IO_PORT`, `XCHAL_SA_REG`, `XCHAL_NCP_SA_LIST`, `XCHAL_CP0_SA_LIST`, `XCHAL_CP1_SA_LIST`, `XCHAL_CP2_SA_LIST`, `XCHAL_CP3_SA_LIST`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `variant/tie.h`, `asm/core.h`, `asm/types.h`, `variant/tie-asm.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- The main risk is architecture-specific behavior that is difficult to exercise without the matching toolchain, configuration, and hardware or hypervisor environment.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `variant/tie.h`, `asm/core.h`, `asm/types.h`, `variant/tie-asm.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_COPROCESSOR_H`, `_SELECT`, `XTENSA_HAVE_COPROCESSOR`, `XTENSA_HAVE_COPROCESSORS`, `XTENSA_HAVE_IO_PORT`.
