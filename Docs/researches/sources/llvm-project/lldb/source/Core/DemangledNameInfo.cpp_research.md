# Research: sources/llvm-project/lldb/source/Core/DemangledNameInfo.cpp

## Purpose
`DemangledNameInfo.cpp` implements `TrackingOutputBuffer`, a specialized Itanium demangler output buffer that records byte ranges for meaningful pieces of a demangled function name: scope, basename, template arguments, function arguments, qualifiers, and suffix.

## Important APIs/Data Structures
- `TrackingOutputBuffer::NameInfo` stores ranges such as `ScopeRange`, `BasenameRange`, `TemplateArgumentsRange`, `ArgumentsRange`, `QualifiersRange`, and `SuffixRange`.
- `shouldTrack` and `canFinalize` gate tracking to the top-level function type, outside template arguments, before or after argument start.
- Update/finalize helpers record range boundaries as printing progresses.
- `enterFunctionTypePrinting` and `isPrintingTopLevelFunctionType` maintain function-printing depth.
- Overridden `printLeft` and `printRight` dispatch selected demangler node kinds to custom implementations.

## Control Flow
Printing enters function-type depth when handling `FunctionType` or `FunctionEncoding`. While printing the left side of a top-level function encoding, return type and name are emitted, scope start/end and basename end are tracked, and nested/template names get special handling. When printing the right side, the argument range starts before parameters, ends after the closing parenthesis, return-type right side is emitted, qualifiers are recorded, and the suffix range is finalized. Generic node kinds fall back to the base `OutputBuffer`.

## Dependencies
The file depends on `lldb/Core/DemangledNameInfo.h` and LLVM's `itanium_demangle` node classes such as `FunctionType`, `FunctionEncoding`, `NestedName`, and `NameWithTemplateArgs`.

## Integration Points
Consumers that need demangled-name segmentation can use the tracked ranges to display or query function basename, scope, arguments, qualifiers, or suffix without reparsing the string. This supports LLDB symbol presentation and name matching behavior layered on top of LLVM's Itanium demangler.

## Risks
The implementation relies on Itanium demangler node kinds and print ordering; upstream demangler changes can shift when ranges should be captured. The template-argument range is inferred from the gap between basename end and argument start, which is correct for common C++ demangled names but explicitly noted as an assumption. Only top-level function types are tracked, so nested function-like text will not receive full segmentation.

## Test/Build Signals
Tests should cover plain functions, scoped methods, templated functions, cv/ref qualifiers, attributes or requires clauses, return types with right-hand components, nested names, and demangler suffix nodes. Build signals include compatibility with LLVM demangler internal APIs, which are more sensitive than stable public LLDB APIs.
