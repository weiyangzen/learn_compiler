# Research: sources/gcc/libitm/config/sh/sjlj.S

## Purpose
Implements the SuperH transactional begin and longjmp assembly stubs. It captures the preserved register state, optional FPU state, and special SH global base register needed to unwind transactional execution safely.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`, and uses a jump-buffer layout matching `config/sh/target.h`. The saved state includes `r8-r14`, CFA, PC, `gbr`, and optional `fpscr` plus `fr12-fr15`.

## Control Flow
The begin path saves the preserved core registers and optional FPU state, materializes the address of `GTM_begin_transaction`, and calls into the generic runtime. The longjmp path restores the buffered state, including `gbr` and optional floating-point registers, reloads the stack pointer and PC, and resumes execution.

## Dependencies
Depends on SH calling conventions, optional FPU configuration macros, and the `gtm_jmpbuf` shape in `config/sh/target.h`. It cooperates with `beginend.cc` by supplying the software jump buffer passed into transaction begin.

## Integration Points
This file is the SH architecture front-end for `_ITM_beginTransaction` and the restore backend for abort/restart paths. It is also one of the few target stubs that has to preserve `gbr`, reflecting SH-specific ABI state.

## Risks
Optional FPU save/restore logic and SH PIC/address-materialization sequences make the code configuration-sensitive. Context bugs here are likely to appear only under aborts or on binaries that actively use `gbr` or the FPU.

## Test/Build Signals
SH builds with and without FPU support are relevant build signals. Runtime abort tests are the primary functional check, especially when preserved registers are live across the transaction boundary.
