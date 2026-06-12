# Research: sources/gcc/libitm/config/aarch64/sjlj.S

## Purpose
Implements the AArch64 assembly stubs for entering a transaction with a saved jump buffer and for restoring that context via `GTM_longjmp`. It also carries AArch64 branch-protection and unwind metadata details that the C++ runtime code cannot express directly.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`. The assembly layout matches `gtm_jmpbuf` from `config/aarch64/target.h` and uses helper CFI macros from `config/generic/asmcfi.h`, plus PAC/BTI selection macros such as `PACIASP`, `AUTIASP`, and `GNU_PROPERTY`.

## Control Flow
`_ITM_beginTransaction` saves callee-saved integer and FP registers plus the caller stack pointer into a stack-allocated jump buffer, passes that buffer to `GTM_begin_transaction`, and returns without restoring the full saved context. `GTM_longjmp` performs the inverse restoration from a provided `gtm_jmpbuf`, resets `sp`, authenticates the return address if needed, and branches to the saved PC.

## Dependencies
Depends on `asmcfi.h`, AArch64 PAC/BTI feature macros, and the exact `gtm_jmpbuf` field order from `config/aarch64/target.h`. The C++ begin/abort logic in `beginend.cc` is the consumer of the saved context passed through these entry points.

## Integration Points
This file is the architecture-specific front door for the public `_ITM_beginTransaction` ABI on AArch64. It integrates with unwinders through `.cfi_*` directives and with ELF consumers through GNU property notes describing BTI/PAC requirements.

## Risks
The saved-layout contract with `gtm_jmpbuf` is strict; any mismatch breaks abort/longjmp recovery catastrophically. PAC/BTI handling is another risk area because incorrect `.cfi` annotations or auth toggling can produce debugger, unwinder, or return-address failures that are architecture-specific.

## Test/Build Signals
Assembly/link success with branch-protection-enabled toolchains is the first signal. Runtime tests that abort transactions, unwind through transactional frames, and run under PAC/BTI-enabled systems are the meaningful behavioral checks.
