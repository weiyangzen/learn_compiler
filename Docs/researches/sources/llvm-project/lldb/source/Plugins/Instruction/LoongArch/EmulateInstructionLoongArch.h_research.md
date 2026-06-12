# Research: sources/llvm-project/lldb/source/Plugins/Instruction/LoongArch/EmulateInstructionLoongArch.h

## Purpose

This header declares LLDB's LoongArch instruction emulator class. Its scope is narrow: it supports PC-modifying instruction emulation for LoongArch architectures, with a current implementation oriented around LoongArch64 branch and jump instructions.

## Important APIs/data structures

- `EmulateInstructionLoongArch` derives from `EmulateInstruction`.
- Static plugin methods include `GetPluginNameStatic`, `GetPluginDescriptionStatic`, `SupportsThisInstructionType`, `SupportsThisArch`, `CreateInstance`, `Initialize`, and `Terminate`.
- Public overrides include `GetPluginName`, `SupportsEmulatingInstructionsOfType`, `SetTargetTriple`, `ReadInstruction`, `EvaluateInstruction`, `TestEmulation`, and `GetRegisterInfo`.
- `IsLoongArch64` checks `m_arch_subtype`.
- `TestExecute` exposes direct dispatch for a raw instruction value.
- Private `Opcode` stores mask/value/callback/name dispatch entries.
- Private callbacks cover branch-zero, floating condition branch, indirect jump-and-link, unconditional branch, branch-and-link, signed and unsigned comparison branches, and a non-jump fallback.

## Control flow

The intended flow is plugin creation for a supported LoongArch architecture and PC-modifying instruction request, instruction fetch, table lookup, callback execution, and optional PC advance. The header separates generic callback names from LoongArch64-specific callback names, allowing the implementation to reject unsupported subtypes before running 64-bit semantics.

## Dependencies

The header depends on `lldb/Core/EmulateInstruction.h`, `lldb/Interpreter/OptionValue.h`, `lldb/Utility/Log.h`, `lldb/Utility/Status.h`, and `<optional>`. It uses LLDB `ArchSpec`, `InstructionType`, `Stream`, `OptionValueDictionary`, `RegisterInfo`, and register kind types.

## Integration points

The class integrates with LLDB's plugin system and the architecture-specific register info provided by process utility code. It exposes generic register lookup for PC/SP/FP/RA through `GetRegisterInfo`, and it is selected only when callers request PC-modifying instruction support.

## Risks

The supported instruction type predicate is intentionally narrow and excludes prologue/epilogue and general emulation. The header declares no unwind-plan creation override. Generic wrapper callbacks imply possible non-64-bit support, but the implementation currently only handles LoongArch64. `TestEmulation` is declared but implemented as false.

## Test/build signals

Compilation requires the matching implementation and LoongArch process utility headers. Behavioral tests should focus on `ReadInstruction`, `EvaluateInstruction`, generic register lookup, branch target computation, link-register updates, and rejection of unsupported architecture subtypes.
