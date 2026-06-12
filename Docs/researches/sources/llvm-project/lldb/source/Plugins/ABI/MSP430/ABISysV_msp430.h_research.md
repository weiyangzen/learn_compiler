# Research: sources/llvm-project/lldb/source/Plugins/ABI/MSP430/ABISysV_msp430.h

## Purpose
Declares the MSP430 SysV ABI plugin class and the ABI hooks LLDB expects for register metadata, calls, returns, unwinding, and validation.

## Important APIs/data structures
`ABISysV_msp430` derives from `RegInfoBasedABI`. It declares standard ABI overrides, `GetRegisterInfoArray`, `GetStackFrameSize`, protected return helper `GetReturnValueObjectSimple`, and `RegisterIsCalleeSaved`. `GetStackFrameSize` returns a fixed 512-byte frame size.

## Control flow
Inline CFA validation requires nonzero 2-byte alignment. Code-address validation accepts all addresses. Construction is routed through `CreateInstance`, with the inherited constructor private.

## Dependencies
The header depends on `lldb/Target/ABI.h` and LLDB private declarations. It references thread, value-list, stack-frame, value-object, unwind-plan, register-info, process, and architecture types.

## Integration points
The plugin name is `sysv-msp430`. The class is compiled by the MSP430 ABI plugin target and supplies register metadata through `RegInfoBasedABI`.

## Risks
The header declares a broad ABI surface while the implementation only supports a subset. The permissive `CodeAddressIsValid` does not catch invalid PCs early. The fixed stack frame size may be a conservative heuristic rather than a full ABI-derived value.

## Test/build signals
Compilation validates virtual method compatibility. Runtime tests should cover MSP430 ABI selection, CFA alignment rejection, fixed stack-frame-size queries, and fallback unwind plan creation.
