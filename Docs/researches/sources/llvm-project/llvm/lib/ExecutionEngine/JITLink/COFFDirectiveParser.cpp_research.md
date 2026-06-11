# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFDirectiveParser.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFDirectiveParser.cpp`
Implements parsing of MSVC `.drectve` command strings using an option table generated from `COFFOptions.td`. It tokenizes Windows command-line syntax with `cl::TokenizeWindowsCommandLineNoCopy`, preserves NUL termination for `ParseArgs`, reports missing-argument errors, and only debug-logs unknown options. Integration role: converts embedded COFF linker directives into structured `InputArgList` for `COFFLinkGraphBuilder`. Risks/study notes: accepted options are only those in the generated table, unsupported directives are silently ignored outside debug builds, and token lifetime is managed through the local `StringSaver`.
