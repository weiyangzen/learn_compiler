# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWebInspectorWasm.cpp

## Purpose
Implements a WebAssembly platform that launches and connects to Apple's WebInspector Wasm LLDB platform service.

## Important APIs/data structures
Defines plugin lifecycle, forced factory creation, constructor connection attempt, destructor server cleanup, `LaunchPlatformServer`, `EnsureConnected`, connect/attach/process-query overrides, and unsupported launch behavior. Important constants include the platform server path, retry count, and retry delay.

## Control flow
Construction attempts to ensure a remote platform connection. Server launch verifies the platform binary, selects separate platform and debugserver ports, launches the server with both ports, then retries remote platform connection to the selected platform port. Attach and process queries call `EnsureConnected` before delegating to `PlatformWasm`; per-pid lookup falls back to bulk process enumeration. Destruction sends `SIGTERM` to the launched server PID.

## Dependencies
Depends on `PlatformWasm`, plugin manager, `Host`, `FileSystem`, `ProcessLaunchInfo`, LLDB logging, LLVM string/error helpers, `<chrono>`, `<csignal>`, and `<thread>`.

## Integration points
Registered as `webinspector-wasm` by `PlatformWasm::Initialize`. Uses the inherited Wasm remote connection path once the WebInspector platform service is launched.

## Risks
The server path is hard-coded and Apple-system-specific. Free ports can race before server bind. Destructor kills only the recorded server PID and assumes ownership. Launching is intentionally unsupported.

## Test/build signals
Validate forced plugin creation, missing server binary errors, successful server launch/connect retry behavior, attach/process enumeration delegation, per-pid fallback, unsupported `DebugProcess`, and SIGTERM cleanup.
