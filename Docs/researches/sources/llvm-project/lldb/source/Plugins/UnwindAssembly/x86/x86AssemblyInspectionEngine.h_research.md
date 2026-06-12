# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/x86/x86AssemblyInspectionEngine.h

## Purpose
This header declares `x86AssemblyInspectionEngine`, the byte-level x86 unwind-plan analysis engine used by the x86 unwind assembly plugin.

## Important APIs and Data Structures
Public APIs are the constructor/destructor, two `Initialize` overloads, `GetNonCallSiteUnwindPlanFromAssembly`, `AugmentUnwindPlanFromCallSite`, and `FindFirstNonPrologueInstruction`. `lldb_reg_info` stores a register name and LLDB register number. Private enums define i386 and x86_64 machine register numbers, and `MachineRegnumToNameAndLLDBRegnum` maps them to LLDB numbers.

## Control flow
The engine must be initialized before inspection. Inspection methods consume a byte buffer and update output offsets or `UnwindPlan` objects. Private helpers classify the current instruction byte pointer and extract immediates or instruction lengths.

## Dependencies
The header depends on LLVM's C disassembler type, LLDB `ArchSpec`, `ConstString`, enumerations, forward declarations, and private definitions. It uses STL `map` and `vector`.

## Integration points
`UnwindAssembly_x86` constructs this engine and calls its public analysis methods. The engine emits LLDB register-numbered unwind plans and can convert from machine register numbers using register context data.

## Risks
The engine is noncopyable, which protects the disassembler context and current-instruction pointer. Callers must initialize register maps before analysis; otherwise public analysis methods fail. The helper declarations show strong coupling to exact x86 byte encodings.

## Test/Build Signals
Header-level build signals come from compiling both the engine implementation and plugin wrapper. Runtime tests should verify initialization through both `RegisterContextSP` and explicit register-info vector paths, plus failure when initialization is skipped.
