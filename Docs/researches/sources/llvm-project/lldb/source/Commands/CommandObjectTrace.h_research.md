# Research: sources/llvm-project/lldb/source/Commands/CommandObjectTrace.h

## Purpose
`CommandObjectTrace.h` declares the top-level `trace` command and a reusable proxy base for trace commands whose implementation comes from the active trace plugin.

## Important APIs/Data Structures
`CommandObjectTrace` derives from `CommandObjectMultiword` and exposes a constructor/destructor. `CommandObjectTraceProxy` derives from `CommandObjectProxy`; it stores whether the command requires a live debug session, a cached delegate command object, and the latest delegate-resolution error string.

The key virtual extension point is `GetDelegateCommand(Trace &trace)`, which subclasses implement to request the plugin-specific command object.

## Control Flow
The header establishes that proxy subclasses call into `DoGetProxyCommandObject` and `GetProxyCommandObject` to resolve the real command at execution/completion time. `GetUnsupportedError` returns `m_delegate_error` so the proxy can present plugin/process resolution failures to the user.

## Dependencies
The header includes `CommandObjectThreadUtil.h`, which brings in command base infrastructure used by the trace command declarations. It relies on `Trace`, `CommandObjectSP`, `CommandInterpreter`, LLVM `Expected`, and `StringRef`.

## Integration Points
`CommandObjectTrace` is used by LLDB command registration to expose the top-level trace namespace. `CommandObjectTraceProxy` is used by command implementations that are common at the UI level but plugin-specific underneath, such as per-thread trace start in `CommandObjectThread.cpp`.

## Risks
Proxy subclasses must return a valid delegate for the active trace plugin or users see the unsupported error. The live-session flag is a policy gate; choosing the wrong value would incorrectly allow or reject post-mortem trace commands. The cached delegate lifetime must remain compatible with command interpreter expectations.

## Test/Build Signals
Build failures would point to changes in `CommandObjectProxy`, `Trace`, or smart pointer types. Runtime tests should validate proxy error strings for missing process, dead process when live-only is required, unsupported trace plugins, and successful delegate dispatch.
