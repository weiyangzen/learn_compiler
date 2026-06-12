# Research: sources/llvm-project/lldb/include/lldb/Target/RegisterContextUnwind.h

## Purpose
`RegisterContextUnwind.h` defines a `RegisterContext` implementation for non-zero stack frames produced by LLDB's unwinder. It reconstructs caller register values from unwind plans, concrete register locations, CFA/AFA values, trap-handler detection, and previous/next unwind frame relationships.

## Important APIs/Data Structures
`RegisterContextUnwind` inherits `RegisterContext` and exposes shared pointer alias `SharedPtr`. Public APIs override register enumeration, register read/write, all-register save/restore, and register-kind conversion. Additional APIs report validity, trap-handler status, CFA, start PC, current PC, and whether the frame behaves like frame zero.

Private `FrameType` distinguishes normal, trap handler, debugger function-call, skip, and invalid frames. Key members include fast/full/fallback unwind plans, all-register availability, frame type, CFA/AFA, start/current PC, current offsets, zeroth-frame behavior flag, symbol context reference and validity, frame number, a register-location map, and parent `UnwindLLDB`.

## Control Flow
Frame zero initializes directly from the live register context. Non-zero frames select fast/full unwind plans, validate them for the current PC, calculate CFA and saved register locations, and provide caller register values by reading from registers, memory, constants, or unavailable markers.

If unwinding appears invalid, the class can detect loops, mark skip frames, try fallback unwind plans, or force-switch plans when the active plan is impossible. Trap-handler status can come from symbols or unwind-plan metadata and can make a mid-stack frame behave like frame zero.

## Dependencies
The class depends on `SymbolContext`, `UnwindPlan`, `RegisterContext`, `RegisterNumber`, and `UnwindLLDB`. It also references architecture-specific friend access for `ArchitectureArm`.

## Integration Points
`UnwindLLDB` creates `RegisterContextUnwind` instances while building `StackFrameList` entries. `StackFrame` uses these contexts to read registers for older frames. Architecture plugins can adopt unwind plans or retrieve caller register values. Symbolication and variable location evaluation depend on correct CFA and register values.

## Risks
Unwind correctness is fragile. Bad unwind plans, hand-written assembly, trap handlers, tail calls, or loops can produce bogus frames or wrong register values. The distinction between volatile unavailable registers and preserved registers inherited from younger frames is important for accurate variable evaluation.

Writing registers through unwind locations can be dangerous because the target location might be memory in an older frame or a register in a younger frame. Fallback plans can recover from bad plans but can also mask deeper unwind metadata issues.

## Test/Build Signals
Tests should cover normal unwinds, frame zero initialization, mid-stack register reads, unavailable volatile registers, preserved register propagation, CFA/start PC reads, trap-handler frames, debugger function-call frames, loop detection, skip-frame recovery, fallback unwind plans, architecture-adopted plans, and symbolication behavior around backed-up return PCs.
