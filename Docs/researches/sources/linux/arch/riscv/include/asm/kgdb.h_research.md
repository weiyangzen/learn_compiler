# Research: sources/linux/arch/riscv/include/asm/kgdb.h

## Purpose
This header provides debugging, tracing, and trap support for the RISC-V Linux port, with its visible interface centered on `arch_kgdb_breakpoint`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_kgdb_breakpoint`.
- Notable macros/constants: `__ASM_KGDB_H_`, `GDB_SIZEOF_REG`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`, `CACHE_FLUSH_IS_SAFE`, `BUFMAX`, `BREAK_INSTR_SIZE`, `DBG_REG_ZERO`, `DBG_REG_RA`, `DBG_REG_SP`, `DBG_REG_GP`, `DBG_REG_TP`.

## Control Flow
This file exposes behavior through helpers such as `arch_kgdb_breakpoint`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_KGDB_H_, ifdef  __KERNEL__, ifdef  CONFIG_RISCV_ISA_C, ifndef 	__ASSEMBLER__.

## Dependencies
- Direct includes: `linux/build_bug.h`.
- Important build-time gates: `CONFIG_RISCV_ISA_C`.

## Integration Points
Integration happens through callers of `arch_kgdb_breakpoint`; neighbor headers such as `linux/build_bug.h`. In practice this places the file inside the RISC-V debugging, tracing, and trap support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ISA_C`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `arch_kgdb_breakpoint`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
