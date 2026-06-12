# Research: sources/llvm-project/lldb/source/Plugins/Disassembler/LLVMC/DisassemblerLLVMC.h

## Purpose
Declares the LLVM MC-backed disassembler plugin class for LLDB.

## Important APIs and Data Structures
`DisassemblerLLVMC` derives from `lldb_private::Disassembler`. It declares the constructor/destructor, static plugin registration methods, `CreateInstance`, `DecodeInstructions`, `FlavorValidForArchSpec`, `IsValid`, `OpInfo`, `SymbolLookup`, and static C callback adapters. Important members include `m_exe_ctx`, `m_inst`, `m_mutex`, `m_data_from_file`, AArch64 ADRP tracking fields, and unique pointers to primary and alternate `MCDisasmInstance`s.

## Control flow
The implementation constructs `MCDisasmInstance` objects during plugin creation. `DecodeInstructions` fills the inherited instruction list. `InstructionLLVMC` is a friend so instruction objects can access disassembler state, callbacks, and MC instances while decoding and printing.

## Dependencies
Includes memory, mutex, optional, string, LLDB `Address`, `Disassembler`, and `PluginManager`. The hidden nested `MCDisasmInstance` type wraps LLVM MC implementation details in the `.cpp` file.

## Integration points
This class is registered under plugin name `llvm-mc` and implements the generic disassembler interface consumed by targets, architecture plugins, command-line disassembly, and breakpoint/delay-slot logic.

## Risks
The class stores mutable context used during printing/symbol lookup (`m_exe_ctx`, `m_inst`, ADRP fields), so concurrency is controlled by `m_mutex` in the implementation. Friend access couples `InstructionLLVMC` tightly to internal state.

## Test/Build Signals
Compilation confirms conformance with the `Disassembler` interface. Runtime signals include plugin creation for known architectures, nonzero bytes decoded by `DecodeInstructions`, and correct flavor validation.
