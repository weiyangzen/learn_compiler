# Research: sources/gcc/libitm/config/powerpc/sjlj.S

## Purpose
Implements the PowerPC transactional begin and longjmp assembly bridge across several ABIs, including ELFv1, ELFv2, Darwin, 32-bit, and 64-bit variants. It saves the preserved register state needed for abort/restart and hands a jump buffer to the generic transaction logic.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`, using macro families `FUNC`, `END`, `HIDDEN`, and `CALL` to abstract ABI differences. The saved state includes general registers, condition register, TOC pointer, optional floating-point state, and optional vector state, matching `config/powerpc/target.h`.

## Control Flow
The begin stub establishes a frame, saves LR/CR/TOC and preserved GPRs, conditionally saves floating-point and vector registers, then calls `GTM_begin_transaction`. The longjmp half restores the buffered state and resumes at the saved PC with the provided return value, again honoring the active PowerPC ABI conventions.

## Dependencies
Depends on `asmcfi.h`, PowerPC ABI macros, and the `gtm_jmpbuf` definition in `config/powerpc/target.h`. HTM logic is not implemented here directly but the saved context is used by `beginend.cc` when software fallback paths abort or restart.

## Integration Points
This file is the public `_ITM_beginTransaction` architecture stub for PowerPC and the abort-path restoration backend. It is also tightly coupled to ABI-specific linker/TOC conventions, making it one of the more system-sensitive transaction entry files.

## Risks
The large matrix of ABI variants increases maintenance risk because one branch can regress while others still build. Optional Altivec/VSX and FP save logic also depends on compile-time feature macros, so build-flag mismatches can cause context corruption.

## Test/Build Signals
Cross-ABI assembly/link tests are important here. Runtime abort tests on configurations with and without FP/vector support provide the clearest validation that the saved-state contract is correct.
