# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/ProcessWasm.h

## Purpose
Declares the WebAssembly process plugin built on top of gdb-remote transport.

## Important APIs and Data Structures
Defines `WasmAddressType`, packed `wasm_addr_t`, and class `ProcessWasm : ProcessGDBRemote`. Important APIs are `CreateInstance`, plugin lifecycle methods, `CanDebug`, `ReadMemory`, `CreateThread`, `GetWasmCallStack`, `GetWasmVariable`, and `GetRegisterInfo` for friends.

## Control Flow
The declared process plugin accepts wasm32 targets, creates `ThreadWasm` instances, validates encoded wasm addresses, and exposes runtime-specific query helpers for stack PCs and virtual variables.

## Dependencies
Depends on `ProcessGDBRemote` and `Utility/WasmVirtualRegisters.h`. It assumes LLDB address types can carry a 64-bit encoding with offset, module id, and type bitfields.

## Integration Points
Integrates gdb-remote transport with wasm-specific thread, unwinder, and register-context classes. `RegisterContextWasm` and `UnwindWasm` are friends because they need access to register metadata and wasm packet helpers.

## Risks
The `wasm_addr_t` conversion uses bitfields and reinterpretation, which is sensitive to layout assumptions despite the size assertion. Any address encoding change must keep read-memory validation, object addresses, and runtime packets aligned.

## Test/Build Signals
Build signals include correct inheritance from `ProcessGDBRemote` and wasm utility headers. Tests should validate address encoding/decoding, plugin selection for wasm32, rejection of core files, and call-stack/variable packet helpers.
