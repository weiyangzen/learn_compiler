# Research: sources/llvm-project/llvm/include/llvm/Support/IOSandbox.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/IOSandbox.h`
Purpose: lightweight compile-time-optional guard for detecting forbidden I/O in sandboxed contexts.

Important symbols/configuration: when `LLVM_ENABLE_IO_SANDBOX` is enabled, `llvm::sys::sandbox::Enabled` is a thread-local flag manipulated via RAII `ScopedSetting`, `scopedEnable()`, and `scopedDisable()`. `violationIfEnabled()` raises `reportFatalInternalError("IO sandbox violation")`. When disabled, the API becomes no-op stubs.

Dependencies/integration: uses `SaveAndRestore<bool>` and fatal error handling. Intended for code paths that want to enforce “no I/O” dynamically while keeping call sites cheap when the feature is off.

Risks: enforcement is cooperative; only code that explicitly calls `violationIfEnabled()` is checked. State is thread-local, so cross-thread behavior depends on each thread’s flag. Fatal termination is hard failure, not recoverable error propagation.

Study notes: this is an instrumentation/safety hook, not OS sandboxing. The dual-mode stub design keeps callers source-compatible regardless of build configuration.
