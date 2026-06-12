# Research: sources/llvm-project/lldb/source/Plugins/ABI/Hexagon/ABISysV_hexagon.h

## Purpose
Declares the Hexagon SysV ABI plugin class and its LLDB ABI hooks for calls, returns, unwinding, register metadata, and validation.

## Important APIs/data structures
`ABISysV_hexagon` derives from `RegInfoBasedABI`. It declares normal ABI overrides plus a specialized LLVM-prototype `PrepareTrivialCall` and `GetReturnValueObjectImpl(llvm::Type&)`. Protected helpers include `CreateRegisterMapIfNeeded`, `GetReturnValueObjectSimple`, and `RegisterIsCalleeSaved`.

## Control flow
Inline CFA validation requires nonzero 8-byte alignment. `CodeAddressIsValid` returns true for any address, reflecting variable-width opcodes and a broad address-space assumption. Construction is routed through `CreateInstance`, with the inherited constructor hidden.

## Dependencies
The header depends on `lldb/Target/ABI.h` and LLDB private declarations. It references thread, value-list, stack-frame, value-object, unwind-plan, register-info, process, architecture, LLVM type, and `ABI::CallArgument` types.

## Integration points
The static plugin name is `sysv-hexagon`. `GetRegisterInfoArray` exposes source-defined register metadata to `RegInfoBasedABI`, while unwind and volatility hooks are consumed by LLDB's unwinder and register-save analysis.

## Risks
The broad code-address validator catches no invalid PC values early. Declared return and argument APIs exceed what the implementation fully supports, so callers need to handle false/null results.

## Test/build signals
Compilation validates the override signatures. Runtime tests should check ABI selection, CFA validation, LLVM-IR expression call setup, and fallback unwind behavior.
