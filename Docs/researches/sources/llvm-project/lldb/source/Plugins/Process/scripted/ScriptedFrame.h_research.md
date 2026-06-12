# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/ScriptedFrame.h

## Purpose
Declares `ScriptedFrame`, LLDB's stack-frame subclass backed by a script object. The header defines the public contract for synthetic/scripted stack frames created either from scripted thread frame lists or from frame-provider logic.

## Important APIs and Data Structures
Important APIs include `ScriptedFrame::Create`, frame property overrides such as `IsInlined`, `IsArtificial`, `IsHidden`, `GetFunctionName`, `GetDisplayFunctionName`, `GetRegisterContext`, and variable access overrides including `GetVariableList`, `FindVariable`, and `GetValueForVariableExpressionPath`. The class stores a `ScriptedFrameInterfaceSP`, a `StructuredData::GenericSP` script object, an optional `VariableListSP`, and uses `DynamicRegisterInfo` for register context construction.

## Control Flow
Callers create a frame through `Create`, which is expected to instantiate or wrap the script object, gather frame identity and symbol/register data through the interface, and return a `StackFrame`-compatible object. Later LLDB frame queries route through the override methods, which delegate to the scripted frame interface and cache variables/register context where appropriate.

## Dependencies
Includes `ScriptedThread.h`, `DynamicRegisterInfo`, `StackFrame`, LLDB forward declarations, and `llvm::Error`. It depends on the scripted thread/process stack for access to script interfaces and on core target classes for symbols, variables, value objects, and register contexts.

## Integration Points
Integrates scripted frames into `StackFrameList` as ordinary `StackFrame` instances, allowing backtrace, variable, register, and expression-path operations to use script-supplied state. It also connects `ScriptedThread` artificial frame loading with the Python scripted frame interface.

## Risks
The header exposes many virtual overrides, so implementation errors can make a scripted frame look valid while returning incomplete variables, bad register contexts, or inconsistent frame identity. Lifetime is sensitive because the script object and interface must outlive frame queries. The `classof` RTTI hook must remain consistent with `StackFrame` casting.

## Test/Build Signals
Build signals include successful override matching against `StackFrame` and linkage with the scripted process plugin. Tests should create scripted frames with and without preexisting script objects, verify frame flags and names, read registers and variables, and exercise failure paths for invalid script objects or malformed register metadata.
