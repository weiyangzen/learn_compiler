# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/ProcessWasm.cpp

## Purpose
Implements process plugin registration, wasm target selection, virtual address validation, call-stack packets, and virtual wasm variable packets.

## Important APIs and Data Structures
Key functions include `Initialize`, `DebuggerInitialize`, `CreateInstance`, `CanDebug`, `CreateThread`, `ReadMemory`, `GetWasmCallStack`, and `GetWasmVariable`. It builds custom gdb-remote packets `qWasmCallStack`, `qWasmLocal`, `qWasmGlobal`, and `qWasmStackValue`.

## Control Flow
Construction initializes Unix-signal compatibility and disables JIT. Plugin creation rejects core-file paths. `CanDebug` accepts explicit plugin selection or wasm32 executable modules. Memory reads decode `wasm_addr_t` and forward valid memory/object addresses to `ProcessGDBRemote`. Call-stack and variable helpers send packets, validate normal responses, decode hex bytes, and return vectors or buffers.

## Dependencies
Depends on `ThreadWasm`, `PluginManager`, `Module`, `Value`, `DataBufferHeap`, `UnixSignals`, gdb-remote communication, and LLVM triples.

## Integration Points
Provides the process side used by `ThreadWasm`, `UnwindWasm`, and `RegisterContextWasm`. It lets wasm engines expose stack and variable state through gdb-remote extensions while keeping LLDB process behavior mostly inherited from `ProcessGDBRemote`.

## Risks
Packet parsing is strict but assumes little-endian 64-bit call-stack entries and nonempty hex responses. Invalid address type handling is limited to read memory. The plugin disables expression JIT, so features relying on JIT remain unavailable for wasm targets.

## Test/Build Signals
Tests should cover plugin selection, invalid core-file creation, address-type errors, successful and failed `qWasmCallStack`, malformed byte counts, and virtual-register packet variants for locals, globals, operand stack, and invalid tags.
