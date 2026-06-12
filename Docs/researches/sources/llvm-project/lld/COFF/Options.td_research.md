# Research: sources/llvm-project/lld/COFF/Options.td

## Purpose
`Options.td` is the TableGen source for the COFF linker's command-line option table. It defines link.exe-compatible slash/dash options, LLD extensions, aliases, boolean `:no` forms, help text, private options, debugging flags, and compatibility no-op options.

## Important APIs and Data Structures
The file defines option helper classes `F`, `P`, `P_priv`, boolean multiclasses `B` and `B_priv`, and many `def` entries consumed by LLVM's option parser. Generated IDs such as `OPT_wrap`, `OPT_map`, `OPT_lldmap`, `OPT_color_diagnostics`, and `OPT_thinlto_index_only` are used by `DriverUtils.cpp`, `MinGW.cpp`, and the main driver.

## Control Flow
There is no runtime control flow in the `.td` file itself. At build time, TableGen emits `Options.inc`, including string tables, prefix tables, and option metadata. At runtime, `COFFOptTable` includes that generated file to parse command-line arguments and directives.

## Dependencies
It includes `llvm/Option/OptParser.td` and relies on LLVM TableGen/OptParser semantics such as `Flag`, `Joined`, `Alias`, `AliasArgs`, `HelpText`, `MetaVarName`, and `Values`.

## Integration Points
This is the source of truth for accepted COFF linker flags. Driver parsing, directive parsing, help output, unknown-option suggestions, LTO flags, PDB flags, MinGW flags, map flags, response quoting, timing, and compatibility no-ops all depend on the generated option IDs.

## Risks
Option spelling and alias precedence are compatibility-sensitive. `/??` and `/?` ordering is explicitly important. Private options still produce generated IDs that code may depend on. Help text changes can affect tests. Adding or renaming options requires corresponding handling in driver logic or deliberate no-op compatibility treatment.

## Test and Build Signals
Build signals include TableGen generation errors and missing `OPT_*` identifiers in C++ files. Tests should cover option spelling, aliases, boolean `:no`, help output, private LLD extensions, ignored compatibility flags, and diagnostics for missing/unknown arguments.

