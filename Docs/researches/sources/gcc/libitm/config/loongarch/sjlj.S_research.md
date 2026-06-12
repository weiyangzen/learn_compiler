# Research: sources/gcc/libitm/config/loongarch/sjlj.S

## Purpose
Implements LoongArch transactional entry and longjmp restoration in assembly. It provides the architecture-specific `_ITM_beginTransaction` ABI stub and the hidden `GTM_longjmp` used on abort or restart paths.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`, includes `asmcfi.h` and `asm.h`, and uses the save layout defined by `config/loongarch/target.h`. The code preserves frame pointer, return address, caller stack pointer, callee-saved scratch GPRs, and optional callee-saved FPRs.

## Control Flow
The begin stub saves preserved registers into a stack-allocated jump buffer, points `fp` at the new frame, and passes the buffer to `GTM_begin_transaction`. The longjmp stub restores saved GPRs and optional FPRs from the provided buffer, reloads the caller `sp`, frame pointer, and return address, and jumps back to the saved PC.

## Dependencies
Depends on LoongArch ABI macros routed through `asm.h`, CFI support via `asmcfi.h`, and the exact `gtm_jmpbuf` layout from `target.h`. `beginend.cc` relies on this file to materialize the transaction begin ABI on LoongArch.

## Integration Points
This file is the LoongArch architecture bridge between compiler-emitted `_ITM_beginTransaction` calls and the C++ transaction lifecycle. It also integrates with unwinders through `.cfi` annotations.

## Risks
The conditional FPR save/restore logic means soft-float and hard-float variants must remain consistent with the C-side struct definition. Any offset mismatch between assembly macros and `gtm_jmpbuf` fields would primarily break abort-path restoration.

## Test/Build Signals
LoongArch assembly/link builds for both float and soft-float configurations are useful build signals. Runtime abort and nested transaction tests are the strongest correctness checks.
