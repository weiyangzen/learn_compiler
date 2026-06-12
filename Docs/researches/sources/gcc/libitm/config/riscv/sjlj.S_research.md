# Research: sources/gcc/libitm/config/riscv/sjlj.S

## Purpose
Implements the RISC-V transactional begin and longjmp assembly stubs. It captures and restores the callee-saved machine context needed for libitm to restart or abort transactions correctly.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`, includes `asmcfi.h` and `asm.h`, and uses the `gtm_jmpbuf` layout from `config/riscv/target.h`. Saved state includes return address, caller stack pointer, frame pointer, `s1-s11`, and optional `fs0-fs11`.

## Control Flow
`_ITM_beginTransaction` saves preserved registers to a stack buffer sized by `ADJ_STACK_SIZE`, updates `fp`, and calls `GTM_begin_transaction`. `GTM_longjmp` restores the saved register state from the provided buffer, reinstates the caller stack pointer, and jumps to the saved return address.

## Dependencies
Depends on the macro definitions in `config/riscv/asm.h`, unwind helpers from `asmcfi.h`, and structure layout from `config/riscv/target.h`. The generic runtime in `beginend.cc` consumes the resulting begin/longjmp ABI.

## Integration Points
This file is the RISC-V implementation of the public transactional begin entry and abort restoration path. It integrates optional floating-point register preservation according to the configured ABI.

## Risks
Because RV32 uses padding to keep stack alignment, layout mismatches are easy to introduce if the C and assembly halves evolve separately. Optional FP save/restore is another risk area because the presence and width of `fs*` registers depend on compile-time ABI macros.

## Test/Build Signals
RISC-V assembly builds across ABI variants are the immediate build signal. Runtime tests that force abort and longjmp are the meaningful functional check.
