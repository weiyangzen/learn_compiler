# Research: sources/linux/arch/x86/math-emu/exception.h

## Purpose
Defines the emulator's exception-bit constants and the `EXCEPTION()` macro used to report faults through `FPU_exception()`.

## Important APIs/Data Structures
Important constants include `EX_INTERNAL`, `EX_StackOver`, `EX_StackUnder`, `EX_Precision`, `EX_Underflow`, `EX_Overflow`, `EX_ZeroDiv`, `EX_Denormal`, and `EX_Invalid`, plus `FPU_BUSY` and `EX_ErrorSummary`. `EXCEPTION(x)` either logs file/line in debug builds or directly invokes `FPU_exception(x)`.

## Control Flow
This header does not implement control flow itself, but it determines how exception sites across the subsystem encode and dispatch error conditions.

## Dependencies
Depends on `fpu_emu.h` for status-word bit names like `SW_C1` when included from C. It is designed for both C and assembly through the `Const_` macro.

## Integration Points
Used across both emulator C files and assembly helpers. It is the shared vocabulary that lets `PARANOID` internal assertions in assembly line up with exception decoding in `errors.c`.

## Risks
Any mismatch between these definitions and the status/control-word interpretation in the rest of the emulator would corrupt exception semantics globally. Because constants are consumed from both C and assembly, representation drift is especially dangerous.

## Test/Build Signals
No local tests exist. The widespread inclusion pattern and the explicit debug macro path are the main integration signals.
