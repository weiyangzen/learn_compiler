# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win_interception.h

## Purpose
`sanitizer_win_interception.h` declares the Windows sanitizer weak-function callback hook used by DLL interception code.

## Important APIs/Data Structures
It defines `RegisterWeakFunctionCallback` as `void (*)()` and declares `AddRegisterWeakFunctionCallback(uptr export_address, RegisterWeakFunctionCallback cb)`.

## Control Flow
Runtime code registers callbacks keyed by sanitizer export address; the DLL implementation invokes them when a weak function is replaced by a user implementation.

## Dependencies
The header is Windows-gated and includes sanitizer common and internal definition headers for `uptr` and shared checks/types.

## Integration Points
It connects sanitizer initialization logic with the Windows weak-function registration path implemented in `sanitizer_win_interception.cpp`.

## Risks
Callbacks must be safe during loader-lock initialization. The key is an address, so mismatched export resolution or different module bases will prevent callbacks from running.

## Test/Build Signals
Compile-time signal is successful inclusion by Windows sanitizer components. Runtime signal is callback execution when `__sanitizer_register_weak_function()` replaces a registered export.
