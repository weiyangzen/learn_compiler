# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/ScriptedFrame.cpp

## Purpose
Implements synthetic stack frames backed by LLDB scripting interfaces. A `ScriptedFrame` asks script code for frame identity, PC/symbol context, register metadata/data, function names, inline/artificial/hidden state, and variables.

## Important APIs/data structures
- `ScriptedFrame::Create` validates thread/process/interpreter state, creates a `ScriptedFrameInterface`, creates or adopts the script object, fetches frame id/PC/symbol context, and builds an optional register context.
- `ScriptedFrame` derives from `StackFrame` and marks itself as `StackFrame::Kind::Synthetic`.
- Register support uses `DynamicRegisterInfo::Create` and `RegisterContextMemory::SetAllRegisterData` over script-provided raw register bytes.
- Variable support uses `ValueObjectList`, existing `Variable` objects when present, or synthetic `Variable` construction for value objects when requested.

## Control flow
Creation may derive the frame class name from a scripted thread interface if no script object is supplied. Once the script object is created, the frame resolves PC into a symbol context unless the interface supplies one directly. Register context creation reads script-provided register-info dictionaries and raw register-context strings, wraps them in `DataBufferHeap`, and installs them into `RegisterContextMemory`. Function-name, display-name, visibility, and variable queries delegate to the scripted frame interface with fallbacks to base `StackFrame` behavior where appropriate.

## Dependencies
Depends on `ScriptedFrame.h`, `RegisterContextMemory`, debugger/script interpreter interfaces, scripted thread/frame interfaces, LLDB symbol/module/address/target/thread/stack-frame/value-object utilities, `DynamicRegisterInfo`, `DataBufferHeap`, and structured data.

## Integration points
Used by the scripted process/thread plugin to materialize frames from script-defined processes. It integrates script-provided register data with normal LLDB register APIs and script-provided values with `frame variable`, expression-path, and variable lookup flows.

## Risks
Script callbacks can fail, return incomplete register metadata/data, or return invalid objects; the code reports these as LLVM errors or LLDB logged errors. Register bytes are copied from a `std::string`, so scripts must provide data in the exact binary layout described by their register-info dictionary. Synthetic variable construction is a workaround and does not give the frame implementation full variable-object creation capability. Several methods assume `m_scripted_frame_interface_sp` remains valid.

## Test/build signals
Built by `lldbPluginScriptedProcess`. Tests should cover scripted frame creation with and without an existing script object, class-name lookup via scripted thread, PC/symbol-context resolution, register context creation failures and successes, function/display names, hidden/artificial/inline flags, variable list population, synthetic variables, and expression-path lookup delegation.
