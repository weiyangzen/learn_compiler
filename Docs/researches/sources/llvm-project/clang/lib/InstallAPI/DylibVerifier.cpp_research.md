# Research: sources/llvm-project/clang/lib/InstallAPI/DylibVerifier.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/DylibVerifier.cpp`
- Purpose: compares frontend-discovered API records against symbols and metadata from a dylib/TextAPI file, tracking verification state and emitting diagnostics.
- Important symbols/configuration: `LibAttrs`, `SymbolContext`, `DWARFContext`, `verifyImpl`, `compareVisibility`, `compareAvailability`, `compareSymbolFlags`, `compareObjCInterfaceSymbols`, `verifyRemainingSymbols`, `verifyBinaryAttrs`, and `takeExports`. It handles reexports, zippered availability, weak/thread-local flags, ObjC class/metaclass/EH symbols, demangling, aliases, and optional dSYM source-location recovery.
- Dependencies: InstallAPI frontend record types, diagnostics, LLVM Mach-O/TextAPI reader APIs, demangler, record slices, and source managers.
- Integration role: this is the policy-heavy verification engine that turns parsed headers plus binary metadata into pass/fail/warning outcomes and a filtered export set.
- Risks/study notes: the logic is stateful across targets and verification modes, so ordering matters. Several rules intentionally accept mismatches or downgrade them depending on mode, obsolete/zippered status, or linker symbol special-casing; understanding those policy gates is key before changing behavior.
