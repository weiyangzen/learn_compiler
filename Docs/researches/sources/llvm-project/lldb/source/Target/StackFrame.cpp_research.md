# Research: sources/llvm-project/lldb/source/Target/StackFrame.cpp

## Purpose
`StackFrame.cpp` implements LLDB's stack-frame object: identity, PC/code address resolution, symbol context caching, variable lookup, frame-base evaluation, register-context creation, language/runtime metadata, value guessing, frame formatting, source/disassembly display, and recognized-frame caching.

## Important APIs and Data Structures
- `StackFrame` constructors initialize regular, history, synthetic, and register-context-backed frames with `StackID`, CFA validity, PC/code address, frame kind, and optional symbol context.
- `m_flags` caches which symbol-context and frame fields have been resolved; custom bits track frame code address, stack-id scope, frame base, locals, and globals.
- `GetStackID`, `GetFrameCodeAddress`, `GetFrameCodeAddressForSymbolication`, and `ChangePC` manage frame identity and PC normalization.
- `GetSymbolContext` lazily resolves target/module/compile unit/function/block/symbol/line information.
- `GetVariableList`, `GetInScopeVariableList`, `FindVariable`, and `GetValueObjectForFrameVariable` expose variables and cache value objects.
- `GetValueForVariableExpressionPath` routes to DIL or legacy expression-path evaluation.
- `GetFrameBaseValue` evaluates DWARF frame-base expressions.
- `GetRegisterContext` asks the owning thread to create a frame register context lazily.
- `GetFunctionName`, `GetDisplayFunctionName`, `GetLanguage`, `GuessLanguage`, `GetLanguageSpecificData`, and inline/synthetic/historical helpers drive UI/runtime behavior.
- `DumpUsingFormat`, `Dump`, `GetStatus`, and `GetRecognizedFrame` support presentation and recognizer integration.

## Control Flow
Frame construction seeds identity and any pre-resolved symbol context. `GetFrameCodeAddress` resolves a raw PC load address into a section-offset address and updates the module field. Symbol resolution uses `GetFrameCodeAddressForSymbolication`, subtracting one from non-zeroth frame PCs so return addresses map to the call site; it then resolves only missing fields and records attempted scopes in `m_flags`. Variable-list resolution starts from the current block, optionally adds compile-unit globals, and records symbol-file errors when no variables are available.

Expression-path lookup chooses DIL when the target enables it; otherwise the legacy path parses leading dereference/address-of, variable names, direct ivar access, anonymous unions, member access, pointer/member syntax validation, array indexing, Objective-C synthetic children, scalar bit ranges, dynamic values, final dereference, and address-of. Frame-base evaluation evaluates the function's DWARF expression in this frame's execution context and caches either the scalar or error. Status display formats the frame, optionally shows source around the line entry, and falls back to disassembly based on debugger settings.

## Dependencies
- `Thread`, `Process`, `Target`, `RegisterContext`, `ExecutionContext`, and `StackFrameList` provide runtime ownership and context.
- Symbol classes (`Module`, `CompileUnit`, `Function`, `Block`, `Symbol`, `SymbolContext`, `SymbolFile`, `VariableList`, `Type`) provide debug information.
- Value classes (`ValueObjectVariable`, `ValueObjectMemory`, `ValueObjectConstResult`) and DIL parser/interpreter support variable expression evaluation.
- `Disassembler`, instruction operands, `ABI`, `LanguageRuntime`, and frame recognizers support value guessing, language metadata, and display filtering.
- `Debugger`, `FormatEntity`, `SourceManager`, `Stream`, and logging utilities support user-facing output.

## Integration Points
- Thread stack-frame lists create and update `StackFrame` instances during unwinding and stop handling.
- Register/unwind code uses `ChangePC`, `GetRegisterContext`, and `m_behaves_like_zeroth_frame` to keep frame and register state synchronized.
- Expression evaluation, variable commands, and UI frame display all depend on this class's symbol and value-object caches.
- Language runtimes provide per-frame structured data; recognizer managers can hide or annotate frames.
- Source/disassembly display honors debugger and target settings.

## Risks
- The class is cache-heavy; stale `m_flags`, symbol context, variable lists, or value objects can produce incorrect frame output after PC or module changes.
- Locking is subtle: `GetValueObjectForFrameVariable` intentionally drops the frame mutex before dynamic-value lookup to avoid lock inversion.
- Historical frames cannot fetch variables or change PC; callers must branch on frame kind.
- Legacy expression-path parsing has many language/type special cases and detailed error paths; regressions can affect user commands directly.
- PC minus one for symbolication is necessary for call-site lookup but wrong behavior for zeroth-like, tail-call, or artificial frames would misidentify source/symbols.

## Test/Build Signals
- Tests should cover frame construction variants, PC resolution, symbol-context lazy resolution, inline function names, historical/synthetic/artificial flags, and frame update methods.
- Variable tests should cover locals, globals, in-scope filtering, direct ivar access, anonymous unions, DIL and legacy paths, pointer/member diagnostics, arrays, Objective-C synthetic children, bitfields, dereference, and address-of.
- Display tests should cover custom frame formats, source context, disassembly fallback modes, missing source, and recognized hidden frames.
- Frame-base tests should cover valid expressions, missing functions, invalid historical CFA, and cached errors.
