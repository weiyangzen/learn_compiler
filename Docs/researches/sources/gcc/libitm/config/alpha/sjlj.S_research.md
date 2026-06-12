# Research: sources/gcc/libitm/config/alpha/sjlj.S

## Purpose
Provides the Alpha-specific setjmp/longjmp assembly bridge for libitm transactions. It captures the callee-saved integer and floating-point state needed so the runtime can restart or abort transactions correctly.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`. The implementation uses a fixed `FRAME` size and saves registers into the layout described by `config/alpha/target.h`’s `gtm_jmpbuf`.

## Control Flow
`_ITM_beginTransaction` builds a stack frame, saves the preserved integer and FP registers plus the caller CFA, and calls `GTM_begin_transaction`. `GTM_longjmp` restores the saved registers from the jump buffer, moves the requested return value into `$0`, restores the stack pointer from the saved CFA, and returns to the saved PC.

## Dependencies
Depends on Alpha calling conventions, PIC vs non-PIC call sequences, and the `gtm_jmpbuf` layout from `config/alpha/target.h`. The begin/rollback logic in `beginend.cc` consumes the saved buffer semantics.

## Integration Points
This is the Alpha entry/exit assembly boundary for the public ITM begin ABI. It integrates directly with transaction abort handling because longjmp restoration is how the runtime resumes execution after an abort path.

## Risks
Assembly save/restore bugs here would usually show up only on abort or nested restart paths, not simple begin/commit flows. The code also has distinct PIC handling, so relocation-mode mistakes can stay latent until a shared-library build is exercised.

## Test/Build Signals
Successful assembly and shared-library linking on Alpha are primary build signals. Runtime signals are abort-path tests and cases that force `GTM_longjmp` to restore preserved FP and integer registers.
