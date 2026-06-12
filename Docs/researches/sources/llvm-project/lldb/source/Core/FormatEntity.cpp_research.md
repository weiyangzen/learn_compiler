# Research: sources/llvm-project/lldb/source/Core/FormatEntity.cpp

## Purpose
`FormatEntity.cpp` implements LLDB's prompt/frame/thread/process formatting language. It parses strings containing `${...}` entities, scopes, alternatives, escapes, dereferences, printf/LLDB/LLVM formatting options, and ANSI tokens into a `FormatEntity::Entry` tree, then renders that tree against debugger state such as execution context, symbol context, addresses, stack frames, threads, processes, targets, variables, and progress reports.

## Important APIs/Data Structures
- `FormatEntity::Entry` is the parsed node type. It stores an entry `Type`, literal string, printf format, LLDB format enum, numeric payload, dereference flag, and `children_stack` for root/scope alternatives.
- Static `Definition` tables (`g_top_level_entries`, `g_frame_child_entries`, `g_function_child_entries`, `g_thread_child_entries`, `g_ansi_entries`, and others) define legal entity names and map them to `Entry::Type` values.
- `FormatEntity::Parse`, `ParseInternal`, `ExtractVariableInfo`, and `ParseEntry` implement the parser.
- `FormatEntity::Formatter::Format` is the main renderer and dispatches by `Entry::Type`.
- `Formatter::DumpValue` handles `${var...}`, `${svar...}`, script variables, expression paths, dereferencing, synthetic values, array ranges, aggregate safeguards, printable representations, and LLVM integer formatting.
- Helper functions include `DumpFile`, `DumpRegister`, `DumpAddressAndContent`, `DumpAddressOffsetFromFunction`, `RunScriptFormatKeyword`, `ScanBracketedRange`, `PrettyPrintFunctionNameWithArgs`, and `FormatThreadExtendedInfoRecurse`.
- `FormatEntity::AutoComplete` provides completion candidates for partially typed format entities.

## Control Flow
Parsing walks the format string looking for special characters `$`, `{`, `}`, `|`, and backslash. Plain text is coalesced into string entries. `{...}` creates a scope entry whose alternatives are separated by `|`; formatting a scope tries each alternative until one fully formats. Backslash escapes support common C-style escapes plus octal and hex byte escapes. `${...}` invokes `ExtractVariableInfo`, validates optional format suffixes, handles leading `*` dereference for variables, maps the variable path through the definition tree, validates LLVM format suffixes after `:`, and appends a typed entry to the parse tree.

Rendering starts at `Formatter::Format`. Root entries require every child to format successfully. String entries write literal text. Escape-code entries emit ANSI only when the target debugger has color enabled. Most other entries dispatch to execution or symbol context: process IDs/files, thread IDs/names/stop reasons/return values, target architecture/file, module/file/language, frame indices/registers/kind, function names/offsets/optimization/inline status, line entries, current-PC arrow, progress status, and separator.

Variable formatting is the most complex path. `DumpValue` resolves an expression path from a `ValueObject`, optionally switches to synthetic values, invokes script callbacks for script entities, scans array ranges, dereferences when requested, chooses value/summary/location/type/name display style, protects aggregate values from invalid raw-value rendering, supports special pointer/array printable representations, applies validated LLVM integer formatting when present, and recursively formats array-range children when extra subpath directions are supplied.

## Dependencies
This file spans many LLDB subsystems: Core (`Address`, `Module`, `Debugger`), DataFormatters (`DataVisualization`, `FormatManager`, `TypeSummary`), Expression (`ExpressionVariable`), Interpreter (`CommandInterpreter`), Symbol (`Block`, `CompileUnit`, `Function`, `LineEntry`, `SymbolContext`, `VariableList`), Target (`ExecutionContext`, `Language`, `Process`, `RegisterContext`, `StackFrame`, `StopInfo`, `Target`, `Thread`), Utility (`AnsiTerminal`, `CompletionRequest`, `FileSpec`, `LLDBLog`, `RegisterValue`, `Stream`, `StructuredData`, `StringList`), and ValueObject APIs. LLVM dependencies include `StringRef`, `Regex`, `formatv`, STL helpers, and target triples.

## Integration Points
The formatter is used anywhere LLDB expands user-configurable format strings: prompts, frame formats, thread formats, disassembly/current-PC displays, progress messages, and data formatter summaries. Language plugins can override function-name rendering through `Language::GetFunctionDisplayName`, `GetFunctionNameFormat`, and `HandleFrameFormatVariable`. Script interpreters can supply script format keywords for frames, processes, targets, threads, and variables. Completion integrates with command-line editing through `CompletionRequest`. Data visualization and `ValueObject` integration make `${var}` behavior consistent with LLDB's synthetic children, dynamic values, summaries, and printable representations.

## Risks
- The parser and renderer are tightly coupled to the static definition tables; adding or renaming an entity requires updates in both definition tables and the `Format` switch.
- Recursive formatting is guarded by `IsInvalidRecursiveFormat`, but array summaries intentionally recurse through variable formatting, so new recursive paths need careful classification.
- Format suffix validation is split across printf-style detection, LLDB format names, special value-object style characters, `tid`, and LLVM integer patterns; ambiguous strings can fail parsing before rendering.
- Variable expression-path handling depends on `ValueObject` aftermath state, synthetic traversal, and dynamic representation. Pointer, array, bitfield, and aggregate special cases are easy to regress.
- Some rendering branches return false when context is missing; root formatting treats any child failure as total failure, so optional data must be wrapped in scopes/alternatives by callers.
- `FormatFileSpec` appears to print filename for `.dirname`, which may be intentional compatibility or a defect worth verifying before relying on it.

## Test/Build Signals
Build coverage needs broad LLDB Core, DataFormatters, Target, Symbol, Interpreter, and ValueObject linkage. Tests should include parser errors for unmatched braces, invalid variables, invalid formats, `tid` misuse, escapes, scope alternatives, and ANSI color toggling. Runtime tests should exercise prompt/frame/thread formats with and without execution context, function-name language plugins, script format keywords, register output, line/file/module fields, `${var}` styles, synthetic values, dereference, arrays and ranges, LLVM integer formatting, current-PC arrows, and autocomplete suggestions.
