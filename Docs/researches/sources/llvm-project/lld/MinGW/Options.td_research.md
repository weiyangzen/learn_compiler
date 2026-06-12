# Research: sources/llvm-project/lld/MinGW/Options.td

## Purpose
Defines the TableGen option grammar for the MinGW frontend, covering GNU-style flags, aliases, ignored options, LTO plugin compatibility options, and LLD-specific extensions.

## Important APIs/Data Structures
Helper classes such as `F`, `J`, `S`, `FF`, `JJ`, and multiclasses `Eq`, `EEq`, `EqLong`, `B`, `BB`, and `B_disable` reduce repeated option definitions. Concrete option IDs include library search, output, subsystem, dynamicbase, gc-sections, demangle, LTO, ThinLTO, PDB, guard, build-id, and ARM64X native-def controls.

## Control Flow
TableGen emits `Options.inc`; `Driver.cpp` includes it to form enum IDs, string tables, prefixes, and `OptTable::Info` rows used by `MinGWOptTable::parse`.

## Dependencies
Depends on `llvm/Option/OptParser.td` and LLVM TableGen's option parser backend.

## Integration Points
Integrated with `MinGW/CMakeLists.txt` for generation and with `Driver.cpp` for parsing and option translation.

## Risks
Aliases and ignored options are compatibility-sensitive. Adding an option without corresponding translation may parse successfully but have no effect; changing spellings can break GCC/clang driver invocations.

## Test/Build Signals
Build signal is successful `MinGWOptionsTableGen`. Driver tests that exercise option parsing, help output, aliases, and `-###` translation catch most regressions.
