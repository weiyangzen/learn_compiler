# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/RegisterContextWasm.h

## Purpose
Declares a wasm-specific register context that exposes real gdb-remote registers plus synthetic wasm virtual registers.

## Important APIs and Data Structures
Declares `WasmVirtualRegisterInfo`, which extends `RegisterInfo` with a wasm register kind and index, and `RegisterContextWasm : GDBRemoteRegisterContext`. Overrides include register count/set queries, register metadata lookup, read/write, invalidation, and register-kind conversion.

## Control Flow
LLDB asks the context for register metadata and values. Real registers fall through to gdb-remote metadata; virtual wasm registers are identified by helper tags, cached in `m_register_map`, and later read from wasm runtime packets.

## Dependencies
Depends on `GDBRemoteRegisterContext`, `ThreadGDBRemote`, `ThreadWasm`, `WasmVirtualRegisters`, LLDB private register types, and `<unordered_map>`.

## Integration Points
Integrates wasm runtime variables into LLDB's register abstraction so locals, globals, and operand-stack entries can be rendered through normal register/value paths even though wasm has no native register file.

## Risks
The context reports no ordinary register count or register sets, so callers must tolerate metadata access through encoded virtual register numbers. Cached `WasmVirtualRegisterInfo` objects mutate size/encoding after reads, which can surprise code expecting static metadata.

## Test/Build Signals
Build signals include successful inheritance from `GDBRemoteRegisterContext`. Tests should verify real PC passthrough, virtual register metadata creation, virtual local/global/stack reads, and write rejection for virtual registers.
