# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABISysV_x86_64.h

## Purpose
Declares the System V x86_64 ABI plugin interface for LLDB. The header defines the public ABI hooks that the implementation provides for calls, argument and return-value handling, unwind-plan generation, register validity, and plugin registration.

## Important APIs and Data Structures
`ABISysV_x86_64` derives from `ABIX86_64`. It overrides `GetRedZoneSize`, `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectImpl`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, `CallFrameAddressIsValid`, `CodeAddressIsValid`, `GetPointerReturnRegister`, `GetPluginName`, and the protected `GetGenericNum`. Static plugin entry points are `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.

## Control flow
Consumers do not instantiate this class directly; the constructor is private through inherited `ABIX86_64` access and the implementation routes construction through `CreateInstance`. LLDB calls static initialization during plugin setup, then dispatches ABI operations through the virtual `ABI` interface once this plugin is selected for a process.

## Dependencies
The header depends on `Plugins/ABI/X86/ABIX86_64.h` and the LLDB ABI, thread, value, register, stack-frame, unwind, and process types referenced by method signatures. It also depends on LLVM `StringRef` for plugin naming.

## Integration points
This header is included by `ABISysV_x86_64.cpp` and by the aggregate X86 ABI initializer in `ABIX86.cpp`. Its relaxed `CallFrameAddressIsValid` policy is part of LLDB unwinding integration for trap-handler frames that may violate 16-byte stack alignment.

## Risks
The inline CFA validator intentionally accepts 8-byte alignment instead of strict SysV 16-byte alignment. That improves trap unwinding but can admit invalid frames. The header exposes protected helpers for register-map creation and simple return extraction that must remain consistent with the implementation's register-name assumptions.

## Test/Build Signals
Compilation verifies that overrides match the base ABI interface. Functional signals are SysV x86_64 ABI plugin registration, correct plugin selection by triple, unwind behavior through signal/trap handlers, and expression-call behavior using the declared hooks.
