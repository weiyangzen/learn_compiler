# Research: sources/llvm-project/lldb/include/lldb/Core/Architecture.h

## Purpose
Declares the architecture plugin interface for behavior that cannot be expressed generically across CPU families. It customizes stop info, breakpoint addresses, address bit handling, memory tags, dynamic register layouts, unwind plans, and trap validation.

## Important APIs/Data Structures
`Architecture` derives from `PluginInterface`. Required API is `OverrideStopInfo`. Optional virtual hooks include `GetBytesToSkip`, `AdjustBreakpointAddress`, `GetCallableLoadAddress`, `GetOpcodeLoadAddress`, `GetBreakableLoadAddress`, `GetMemoryTagManager`, register reconfiguration checks and application, `GetArchitectureUnwindPlan`, and `IsValidTrapInstruction`.

## Control Flow
Core LLDB code calls these hooks at architecture-sensitive decision points: after stops, while placing breakpoints, converting code addresses, after register writes, during unwinding, and when validating observed trap bytes.

## Dependencies
Depends on plugin interface, dynamic register info, memory tag manager, register context unwind, `Thread`, `Symbol`, `Address`, `Target`, `DataExtractor`, and LLVM byte arrays.

## Integration Points
Architecture plugins implement this interface and are selected by target architecture. `Address` and breakpoint placement use callable/opcode/breakable address hooks.

## Risks
Wrong address adjustments can place breakpoints at non-executable instructions or set invalid PCs. Register reconfiguration must invalidate stale register data when scalable/vector layouts change. Trap validation must handle architecture-specific instruction encodings.

## Test/Build Signals
Architecture-specific LLDB tests, ARM/Thumb breakpoint tests, PPC64 prologue/entry tests, AArch64 memory-tag/register tests, and unwind tests exercise these hooks.
