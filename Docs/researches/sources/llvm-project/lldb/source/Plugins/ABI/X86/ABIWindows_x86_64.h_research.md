# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABIWindows_x86_64.h

## Purpose
Declares the Windows x86_64 ABI plugin class for LLDB. It defines the virtual ABI hooks used by expression calls, argument reading, return values, unwinding, and register volatility on Windows targets.

## Important APIs and Data Structures
`ABIWindows_x86_64` derives from `ABIX86_64`. It overrides `GetRedZoneSize`, call preparation, argument extraction, return-value setting and reading, default unwind plans, register volatility, CFA validation, code-address validation, pointer return-register selection, plugin naming, and generic register-number mapping. Static APIs are `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.

## Control flow
The class is constructed only through `CreateInstance`, using the inherited constructor privately. LLDB's plugin manager calls the static registration methods; selected process ABI operations then dispatch through the declared virtual overrides.

## Dependencies
The header includes `ABIX86_64.h` and relies on LLDB forward declarations for thread, process, value, stack-frame, compiler type, register info, status, and unwind-plan types. LLVM `StringRef` is used for plugin identity.

## Integration points
The class participates in the X86 ABI plugin family through `ABIX86.cpp`. Its inline CFA validator relaxes Windows's 16-byte stack expectation to 8-byte alignment for callback/exception-dispatcher frames such as `KiUserExceptionDispatcher` and `KiUserCallbackDispatcher`.

## Risks
Inline address validators are permissive: all 64-bit code addresses are accepted because x86 has variable-width instructions, and CFA validation only rejects zero or non-8-byte-aligned addresses. The header's protected helpers must remain synchronized with the implementation's return-value and register-name logic.

## Test/Build Signals
Successful compilation confirms override signatures. Behavioral signals are plugin registration under `windows-x86_64`, correct selection for Windows triples, expression-call setup using four argument registers, and unwinding through Windows callback/exception frames.
