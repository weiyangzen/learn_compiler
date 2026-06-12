# Research: sources/llvm-project/lldb/include/lldb/Target/StackFrame.h

## Purpose
`StackFrame.h` defines LLDB's core stack frame abstraction. A frame can represent a live concrete frame, an inline/synthetic presentation, a historical frame, or an artificial frame. It provides access to frame identity, code addresses, symbol context, CFA/frame base, register context, variables, value objects, disassembly, status output, language data, frame recognizer data, and execution context.

## Important APIs/Data Structures
`StackFrame` inherits `ExecutionContextScope` and `enable_shared_from_this`. It has LLVM-style RTTI support. `ExpressionPathOption` controls variable expression path behavior, and `Kind` distinguishes regular, history, and synthetic frames.

Constructors support frames with only PC/CFA data or with a `RegisterContextSP` and `Address`. Major APIs include `GetStackID`, `GetFrameCodeAddress`, `GetFrameCodeAddressForSymbolication`, `ChangePC`, `GetSymbolContext`, `GetFrameBaseValue`, `GetFrameBaseExpression`, `GetFrameBlock`, `GetRegisterContext`, `GetVariableList`, `GetInScopeVariableList`, `GetValueForVariableExpressionPath`, `HasDebugInformation`, `Disassemble`, multiple dump/status methods, `IsInlined`, `IsSynthetic`, `IsHistorical`, `IsArtificial`, `IsHidden`, language-specific data, function/display names, frame index accessors, variable value object creation, language guessing, value guessing by address/register offset, `FindVariable`, execution-context calculations, and `GetRecognizedFrame`.

State includes weak thread pointer, visible and concrete frame indices, register context, `StackID`, frame code address, cached `SymbolContext`, flags, frame base/error cache, recognizer generation, CFA validity, frame kind/artificial flags, zeroth-frame behavior, containing frame-list ID, variable/value caches, optional recognized frame, disassembly cache, and recursive mutex.

## Control Flow
Stack frames lazily resolve expensive data. Symbol context is filled to the requested scope on demand. Variables and value objects are cached after lookup. Frame recognizer data is cached with a generation counter. Disassembly and frame base are also cached.

Address handling distinguishes user-visible PC from symbolication address. Mid-stack return PCs may be adjusted for source/variable lookup, while frame zero and trap-like frames can behave as currently executing frames. Variable expression paths are evaluated either through legacy parsing or DIL mode depending on call parameters.

## Dependencies
The header depends on `FormatEntity`, `SymbolContext`, `ExecutionContextScope`, `StackID`, `Flags`, `Scalar`, `Status`, `StreamString`, `StructuredData`, `UserID`, and `ValueObjectList`, plus many forward-declared LLDB types such as `Thread`, `RegisterContext`, `VariableList`, `ValueObject`, `Block`, and recognizers.

## Integration Points
`StackFrameList` owns and indexes frames. `Thread` exposes selected/current frames. `RegisterContext` supplies register values. Symbol files and modules provide symbol context, variables, blocks, and frame base expressions. Frame recognizers can hide frames, provide recognized arguments, and choose a relevant frame. Expression evaluation and `frame variable` commands depend heavily on this interface.

## Risks
Lazy caches must be invalidated when process stop IDs, PC, selected inline depth, recognizer generation, or symbol information change. Historical/synthetic/artificial frames may not support registers or locals; callers must handle null contexts and limited variable availability.

PC adjustment for symbolication is subtle and can affect line tables, DWARF location lists, inlined frames, and tail/noreturn calls. Variable expression path parsing has compatibility risk between legacy and DIL modes. Recursive locking reduces deadlock risk inside frame operations but does not eliminate broader thread/list lock ordering risks.

## Test/Build Signals
Tests should cover regular, inline, synthetic, historical, and artificial frames; frame ID stability; PC changes; symbolication address differences; frame base and CFA behavior; register context availability; variable lookup and expression paths in legacy and DIL modes; frame dumping/status formats; hidden frame recognizers; language guessing; value guessing; selected frame interactions; and cache invalidation across stops.
