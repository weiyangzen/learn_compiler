# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulateInstructionARM.h

## Purpose

This header declares LLDB's ARM instruction emulation plugin surface. It defines the plugin-facing `EmulateInstructionARM` class, its instruction-set state, ARM/Thumb encoding identifiers, opcode dispatch record shape, and the large set of instruction-specific emulator callbacks used by the ARM implementation. It also declares `ITSession`, which tracks Thumb IT block progression, and `ARMSingleStepBreakpointLocationsPredictor`, which adapts ARM emulation for single-step breakpoint prediction.

## Important APIs/data structures

- `ARMSingleStepBreakpointLocationsPredictor` derives from `SingleStepBreakpointLocationsPredictor` and overrides `GetBreakpointSize`.
- `ITSession` stores `ITCounter` and `ITState`; public methods initialize, advance, query, and read the current condition for Thumb IT blocks.
- `EmulateInstructionARM` derives from `lldb_private::EmulateInstruction`.
- Static plugin API includes `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, `CreateInstance`, and `SupportsEmulatingInstructionsOfTypeStatic`.
- Runtime API overrides include `SetTargetTriple`, `ReadInstruction`, `SetInstruction`, `EvaluateInstruction`, `GetInstructionCondition`, `TestEmulation`, `GetRegisterInfo`, and `CreateFunctionEntryUnwind`.
- `Mode` tracks ARM versus Thumb decoding state.
- `ARMEncoding` distinguishes A1-A5 and T1-T5 encoding forms.
- `ARMOpcode` is the dispatch table record: mask, value, architectural variants, encoding, VFP variants, instruction size, callback pointer, and readable name.
- Helper data structures include `AddWithCarryResult` and numerous helper methods for CPSR manipulation, PC writes, memory access, shifts, flag writes, and core register reads/writes.

## Control flow

The class is intended to run through LLDB's `EmulateInstruction` lifecycle: plugin creation, architecture selection, opcode fetch or injection, instruction condition evaluation, opcode table lookup, and dispatch to a member callback. `ReadInstruction` and `SetInstruction` prepare `m_opcode`, `m_addr`, and mode-specific state. `EvaluateInstruction` is the expected top-level execution path that checks conditions and invokes callbacks selected by `GetARMOpcodeForInstruction` or `GetThumbOpcodeForInstruction`.

Instruction callbacks are grouped by domain: prologue/epilogue helpers, branches and PC writes, arithmetic and logical operations, shifts, loads, stores, VFP/NEON loads and stores, and exception/system-like cases. The helper APIs model ARM pseudocode names such as `MemA`, `MemU`, `BranchWritePC`, `BXWritePC`, `ALUWritePC`, `CPSRWriteByInstr`, and `AddWithCarry`, giving implementation files a common vocabulary close to the ARM architecture manual.

## Dependencies

The header depends on `Plugins/Process/Utility/ARMDefines.h`, `lldb/Core/EmulateInstruction.h`, `lldb/Utility/Status.h`, and `<optional>`. It uses LLDB types including `ArchSpec`, `Opcode`, `Address`, `Target`, `RegisterInfo`, `UnwindPlan`, `OptionValueDictionary`, `Stream`, `InstructionType`, and `RegisterKind`.

## Integration points

The plugin integrates with LLDB's plugin manager through the static create/register methods declared here. It integrates with LLDB register and memory access through inherited `ReadMemoryUnsigned`, `WriteMemoryUnsigned`, `ReadRegister*`, and `WriteRegister*` behavior. It also integrates with unwinding through `CreateFunctionEntryUnwind` and with stepping through `GetSingleStepBreakpointLocationsPredictorCreator`.

The declared callbacks provide the behavioral contract consumed by opcode tables in the ARM implementation. The `Context` values set by helper methods are important because LLDB uses them to classify stack adjustment, register save/restore, branch, memory load/store, and PC advance effects.

## Risks

The header exposes a very broad callback surface, so changes to register numbering, context classification, or condition handling can affect many instruction families. The `MemA` and `MemU` helpers are documented stubs over generic LLDB memory access rather than a complete hardware memory model, so behavior involving privilege, alignment, exclusive monitors, or system registers is intentionally approximate. Thumb IT block state is stored in the emulator instance; any mismatch between opcode fetch boundaries and `ITSession` advancement could produce incorrect condition handling.

Some architecture details are declared here without implementation in this file, so validating behavior requires pairing this header with the implementation files outside this work item. The static support predicate allows `Any`, `PrologueEpilogue`, and `PCModifying`, so callers may expect wider behavior than a given opcode table actually implements.

## Test/build signals

The header should build only when included with LLDB core and ARM utility headers available. There is no local standalone test in this file, but the declared `TestEmulation` hook suggests dictionary-driven emulator tests exist in the implementation path. Useful build signals include successful compilation of the ARM instruction plugin and any tests that exercise prologue unwind creation, single-step breakpoint prediction, Thumb IT blocks, PC-modifying instructions, and stack memory contexts.
