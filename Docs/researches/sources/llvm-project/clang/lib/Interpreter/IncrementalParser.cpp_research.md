# Research: sources/llvm-project/clang/lib/Interpreter/IncrementalParser.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/IncrementalParser.cpp`
- Purpose: performs incremental parsing by feeding each user input as a virtual source file into a persistent parser/sema state and registering resulting PTUs.
- Important symbols/configuration: constructor creates a `Parser` over the existing preprocessor/sema; `Parse` remaps input into a virtual file, enters it via `Preprocessor::EnterSourceFile`, and then delegates to `ParseOrWrapTopLevelDecl`; `ParseOrWrapTopLevelDecl` creates a fresh TU partition, handles REPL EOF sentinels, drives top-level parsing, performs eager instantiations, and calls `HandleTranslationUnit`; `CleanUpPTU` removes declarations from lookup maps and the identifier resolver on failure/undo; `RegisterPTU` binds the TU to a new LLVM module from `IncrementalAction`.
- Dependencies: parser/sema/preprocessor/source manager internals, `PartialTranslationUnit`, `IncrementalAction`, LLVM crash recovery and modules.
- Integration role: this is the incremental frontend core that lets the interpreter extend a live AST and module sequence one input chunk at a time.
- Risks/study notes: cleanup is partial and explicitly notes that TU deallocation is not performed. The code relies on internal lookup-map surgery to undo state, which is powerful but sensitive to AST storage/layout changes.
