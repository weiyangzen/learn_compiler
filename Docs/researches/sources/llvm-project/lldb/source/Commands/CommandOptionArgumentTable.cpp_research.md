# Research: sources/llvm-project/lldb/source/Commands/CommandOptionArgumentTable.cpp

## Purpose
Provides dynamic help text callbacks for command option argument types and validates the generated argument table ordering at compile time.

## Important APIs/Data Structures
Defines callback functions such as `RegisterNameHelpTextCallback`, `BreakpointIDHelpTextCallback`, `FormatHelpTextCallback`, `LanguageTypeHelpTextCallback`, `SummaryStringHelpTextCallback`, `ExprPathHelpTextCallback`, and `arch_helper`. Uses `FormatManager`, `Language`, `StreamString`, `StringList`, and the generated `g_argument_table`.

## Control Flow
Most callbacks return static explanatory text. `FormatHelpTextCallback` lazily builds and caches a list of supported LLDB formats. `LanguageTypeHelpTextCallback` lazily asks `Language::PrintAllLanguages` for supported languages. `arch_helper` lazily lists supported architecture names. `TableValidator` recursively instantiates static assertions that `g_argument_table[I].arg_type == I`.

## Dependencies
Depends on interpreter argument table declarations, data formatter format names, language enumeration printing, architecture-name listing, and LLVM `StringRef`.

## Integration Points
Used by command help and option display paths that need richer argument descriptions. The static validator ties this translation unit to the generated argument table layout and `CommandArgumentType` enumeration.

## Risks
Cached strings must outlive returned `StringRef`s, which is handled by static storage. The recursive validator catches ordering drift at build time but can make enum/table changes fail in this file. Help text is user-facing and can become stale when formats, languages, or expression-path features evolve.

## Test/Build Signals
The strongest signal is a successful compile of this file after generated argument table changes. User-facing smoke tests should run `help` for commands using register names, breakpoint IDs, formats, languages, summary strings, expression paths, and architectures.
