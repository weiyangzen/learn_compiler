# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/RegisterContextWasm.cpp

## Purpose
Implements wasm register access, including lazy metadata for virtual locals/globals/operand-stack values.

## Important APIs and Data Structures
Implements `ConvertRegisterKindToRegisterNumber`, `GetRegisterCount`, `GetRegisterInfoAtIndex`, `GetRegisterSetCount`, `GetRegisterSet`, `ReadRegister`, `InvalidateAllRegisters`, and `WriteRegister`.

## Control Flow
The constructor disables read-all and write-all gdb-register modes. Register metadata lookup extracts wasm tag/index from the requested number; non-wasm locations delegate to gdb-remote metadata, while wasm locations allocate `WasmVirtualRegisterInfo`. `ReadRegister` delegates named real registers to gdb-remote and otherwise asks `ProcessWasm::GetWasmVariable`, wraps the response in `DataExtractor`, updates byte size/encoding, and loads a `RegisterValue`. Writes delegate only for real registers.

## Dependencies
Depends on `ProcessWasm`, `ThreadWasm`, gdb-remote register context, `RegisterValue`, logging, and LLVM errors.

## Integration Points
Connects virtual register numbers from wasm debug info to runtime gdb-remote extension packets. It is used by `ThreadWasm` for frame zero and by `UnwindWasm` for nonzero frames.

## Risks
A null-check on `thread` occurs after dereferencing the casted process path, and static casts assume the process/thread are wasm types. Virtual register metadata lacks names and sets, so UI behavior depends on callers handling anonymous registers. Failed packets only log and return false.

## Test/Build Signals
Tests should read real PC, read each virtual register kind, handle failed packet responses, validate byte-size updates, and confirm writes to virtual registers fail while real-register writes still use gdb-remote.
