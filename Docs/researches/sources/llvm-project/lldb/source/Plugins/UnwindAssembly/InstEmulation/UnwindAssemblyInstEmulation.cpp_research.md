# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/InstEmulation/UnwindAssemblyInstEmulation.cpp

## Purpose
This file implements the `inst-emulation` unwind assembly plugin. It disassembles function bytes, runs an `EmulateInstruction` plugin over prologue/epilogue instructions, and records stack/frame-register effects as `UnwindPlan::Row` updates.

## Important APIs and Data Structures
Key entry points are `GetNonCallSiteUnwindPlanFromAssembly`, `CreateInstance`, `Initialize`, and `Terminate`. The implementation uses `UnwindState` from the header, `RegisterValueMap`, `m_pushed_regs`, `m_branch_offset`, and the current `UnwindPlan::Row`. Static callbacks `ReadMemory`, `WriteMemory`, `ReadRegister`, and `WriteRegister` are registered with the instruction emulator.

## Control flow
The thread-based overload reads function bytes from the target process, then delegates to the byte-buffer overload. The byte-buffer overload seeds the unwind plan with `CreateFunctionEntryUnwind`, disassembles bytes, initializes synthetic CFA register state, and traverses instructions with a work deque. It stores unwind state by instruction offset so forward branch targets and fall-through paths can reuse correct state.

During emulation, register and memory callbacks translate instruction contexts into CFI changes. Pushes record saved registers at CFA offsets. Stack-pointer and frame-pointer writes update the CFA rule. Pops can restore registers and switch CFA tracking back from frame pointer to stack pointer. Branch write contexts set `m_branch_offset`, allowing the outer loop to enqueue branch targets.

## Dependencies
The implementation depends on LLDB `Address`, `Disassembler`, `InstructionList`, `EmulateInstruction`, `UnwindPlan`, `Thread`, `Process`, `Target`, logging utilities, `DataExtractor`, and register-value helpers. It also uses LLVM `SmallSet` for instruction visitation.

## Integration points
`LLDB_PLUGIN_DEFINE` and `PluginManager::RegisterPlugin` expose the plugin as `inst-emulation`. `CreateInstance` asks `EmulateInstruction::FindPlugin` for an architecture-specific prologue/epilogue emulator, so this plugin only works when an emulator exists for the architecture.

## Risks
The analysis uses synthetic register values and zero-filled memory reads, so instruction patterns that depend on actual memory contents can be approximated. Branch handling is limited to offsets surfaced by emulator contexts and only enqueues in-range targets. Missing or incorrect emulator callbacks can produce wrong unwind rows. The call-site augmentation, fast unwind, and first-non-prologue methods intentionally return false, so other plugins must cover those capabilities.

## Test/Build Signals
Build signals come from the `lldbPluginUnwindAssemblyInstEmulation` target. Runtime signals include verbose `LLDBLog::Unwind` traces, nonzero unwind row counts, correct CFI around pushes/pops/frame-pointer setup, and regression tests for branch-containing prologues and epilogues on architectures with instruction emulation support.
