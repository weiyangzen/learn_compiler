# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM64/EmulateInstructionARM64.h

## Purpose

This header declares the ARM64 instruction emulator plugin class used by LLDB. It defines plugin registration entry points, supported instruction-type policy, ARM64-specific enums, processor-state representation, opcode dispatch metadata, and the callback surface implemented in the corresponding `.cpp` file.

## Important APIs/data structures

- `EmulateInstructionARM64` derives from `lldb_private::EmulateInstruction`.
- Static plugin methods include `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, and `CreateInstance`.
- `SupportsEmulatingInstructionsOfTypeStatic` returns true for `Any` and `PrologueEpilogue`, but false for `PCModifying` and `All`.
- Public overrides include `SetTargetTriple`, `ReadInstruction`, `EvaluateInstruction`, `TestEmulation`, `GetRegisterInfo`, and `CreateFunctionEntryUnwind`.
- Architecture enums model address modes, branch types, count/reverse/bitwise operations, exception levels, extension and shift types, memory operations, constraints, access types, and stack pointer selection.
- `ProcState` stores PSTATE-like bitfields including NZCV flags, AArch32 compatibility bits, interrupt masks, exception level, register width, and SP selection.
- Protected `Opcode` contains mask/value dispatch metadata and a member callback pointer.

## Control flow

The class is constructed with an `ArchSpec` and stores two processor-state snapshots: `m_opcode_pstate` and `m_emulated_pstate`. The expected execution path is fetch/read instruction, find an opcode descriptor, evaluate condition state if needed, dispatch to a callback, and optionally auto-advance PC. Branch callbacks use `BranchTo`; arithmetic uses `AddWithCarry`; memory callbacks use the address mode enum to specialize templated implementations.

## Dependencies

The header depends on ARM process utility definitions, LLDB `EmulateInstruction`, LLDB option values, `Status`, and `<optional>`. It uses LLDB types such as `ArchSpec`, `InstructionType`, `Stream`, `OptionValueDictionary`, `RegisterInfo`, `UnwindPlan`, `RegisterKind`, and address types.

## Integration points

This class integrates with LLDB's plugin and instruction emulation framework. Register lookup bridges generic LLDB register IDs to architecture-specific LLDB register numbers. Function-entry unwind integrates with LLDB's unwind planner. Callback context values produced by implementation methods are consumed by LLDB stack unwinding, stepping, and memory/register tracking.

## Risks

The header advertises only prologue/epilogue and any-instruction support, not explicit PC-modifying support, even though branch callbacks are declared. `TestEmulation` is hard-coded inline to return false, so tests must be external or absent. The `ProcState` bitfield layout is convenient but depends on C++ bitfield behavior and is not a serialized architectural state. Many enums are declared for broader ARM64 pseudocode coverage than the implementation currently provides, so the public shape is wider than the implemented subset.

## Test/build signals

Compilation requires the matching implementation and ARM64 register utility headers. Behavioral signals include successful `GetRegisterInfo` mapping for generic PC/SP/FP/RA/FLAGS, a valid function-entry unwind plan, correct auto-PC advance, and opcode-specific tests for the declared callbacks. The disabled inline test hook is a notable absence.
