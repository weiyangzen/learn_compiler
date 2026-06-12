# Research: sources/llvm-project/lldb/source/Plugins/Architecture/Mips/ArchitectureMips.cpp

## Purpose
Implements MIPS-specific LLDB architecture behavior for plugin selection, MIPS16/microMIPS callable/opcode address conversion, delay-slot-aware breakpoint adjustment, previous-instruction discovery, and trap validation.

## Important APIs and Data Structures
Core methods are `Initialize`, `Terminate`, `Create`, `GetCallableLoadAddress`, `GetOpcodeLoadAddress`, `GetBreakableLoadAddress`, `GetInstructionAtAddress`, and `IsValidTrapInstruction`. The class stores an `ArchSpec` in `m_arch`. Breakpoint adjustment uses `Target`, `Address`, `Module`, `SymbolContext`, `Disassembler`, `InstructionList`, and instruction delay-slot metadata.

## Control flow
The factory accepts any `ArchSpec::IsMIPS()` architecture. Callable address conversion sets bit 0 for alternate ISA or bit-1-marked addresses; opcode address conversion clears bit 0. For breakpoints, LLDB resolves the address, determines offset from function start, decodes a small window before the target address, and if the previous instruction has a delay slot, moves the breakpoint back by that instruction's byte size.

## Dependencies
Uses LLDB address, disassembler, module, plugin, function/symbol context, section-load, target, arch-spec, and logging APIs plus LLVM endian helpers. The Mips CMake target links `lldbCore`, `lldbTarget`, `lldbUtility`, and LLVM `Support`.

## Integration points
Breakpoint placement integrates with the generic target breakpoint path through `GetBreakableLoadAddress`. The implementation depends on the disassembler plugin to identify prior instruction sizes and delay slots. Address conversion integrates with calls, breakpoints, and disassembly for MIPS ISA modes.

## Risks
Previous-instruction detection is heuristic and scans at most six bytes for MIPS16/microMIPS or four bytes for regular MIPS. Ambiguous decode windows intentionally leave the original address unchanged. `GetInstructionAtAddress` assumes a disassembler plugin is available and returns meaningful delay-slot metadata.

## Test/Build Signals
Build success for `lldbPluginArchitectureMips` is the compile signal. Runtime signals include adjusted breakpoints for MIPS delay slots, correct behavior for MIPS16/microMIPS address bits, and valid trap matching with ignored BREAK immediate fields.
