# Research: sources/llvm-project/lldb/source/Plugins/Disassembler/LLVMC/DisassemblerLLVMC.cpp

## Purpose
Implements LLDB's LLVM MC-backed disassembler plugin. It creates LLVM target-specific MC disassemblers, decodes bytes into LLDB `Instruction` objects, prints instructions and comments, classifies instruction behavior, and performs symbol lookup for disassembly annotations.

## Important APIs and Data Structures
Key types are `DisassemblerLLVMC`, nested `MCDisasmInstance`, and `InstructionLLVMC`. `MCDisasmInstance` owns LLVM `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCAsmInfo`, `MCContext`, `MCDisassembler`, `MCInstPrinter`, and optional `MCInstrAnalysis`. X86-specific helpers parse opcodes for `InstructionControlFlowKind`. Public plugin methods include `CreateInstance`, `DecodeInstructions`, `Initialize`, `Terminate`, `FlavorValidForArchSpec`, `OpInfo`, and `SymbolLookup`.

## Control flow
Construction validates the requested flavor, normalizes ARM/Thumb triples, chooses CPU/features for MIPS, AArch64, and RISC-V, then creates a primary MC disassembler and optional alternate disassembler for ARM Thumb or MIPS16/microMIPS. `DecodeInstructions` walks the data buffer, constructs `InstructionLLVMC` objects, decodes each instruction with the appropriate primary/alternate disassembler based on address class, and appends successful instructions. Instruction objects lazily compute mnemonic text, comments, branch/load/call/barrier/authentication flags, delay slots, and control-flow classification.

## Dependencies
Uses LLVM C disassembler constants, target registry, MC layer, target initialization, AArch64 parser helpers, and LLDB address, module, symbol context, execution context, process, register, section-load, stack-frame, target, data-extractor, regex, logging, and stream APIs. Its CMake target links all enabled LLVM targets plus MC disassembler libraries.

## Integration points
Registered as `llvm-mc` through `PluginManager` and selected by `Disassembler::FindPlugin`. Architecture plugins such as MIPS depend on its delay-slot metadata. Symbol lookup integrates with target/module address resolution and includes AArch64 ADRP+ADD tracking for PC-relative address annotations.

## Risks
Feature selection is architecture-specific and defaults are broad, especially AArch64 `+all` and RISC-V default feature enabling. Alternate disassembler creation failure invalidates the plugin for ARM/MIPS cases. Symbolication and instruction classification depend on LLVM MC behavior and may drift with backend changes. Stateful AArch64 ADRP tracking is sensitive to instruction order.

## Test/Build Signals
Build success verifies LLVM MC API compatibility. Runtime signals include decoding for x86, ARM/Thumb, AArch64, MIPS, and RISC-V targets; correct Intel/AT&T flavor validation for x86; valid delay-slot and control-flow metadata; and symbolized PC-relative operands where target context is available.
