# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/toy.cpp

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/toy.cpp`
- Purpose: MCJIT-based Kaleidoscope driver with module-level caching support and optional IR preloading. It is the main executable under test in the cached benchmark flow.
- Important symbols: command-line flags `-input-IR` and `-use-object-cache`; helper utilities `GenerateUniqueName()` and `MakeLegalFunctionName()`; `MCJITObjectCache` persists compiled objects for IR-tagged modules; `MCJITHelper` manages many modules, execution engines, cross-module symbol lookup, and lazy compilation; `HelpingMemoryManager` extends symbol resolution across engines.
- Dependencies/config: uses `MCJIT`, `ObjectCache`, `SectionMemoryManager`, `IRReader`, filesystem/path utilities, and legacy scalar optimization passes. IR-loaded modules are tagged with module IDs prefixed by `IR:` so cache logic can recognize them.
- Integration role: this is the “cached MCJIT” experiment harness. New definitions go into helper-managed modules, cross-module calls are resolved through `MCJITHelper`, and IR-backed libraries can reuse cached object files across runs.
- Risks/study notes: visible compile-time issue at the end of `main()` calls `TheHelper->print(errs())`, but the helper class defines `dump()` rather than `print()`. `PrototypeAST::Codegen()` creates functions under mangled `FnName` but, on conflict, looks up `M->getFunction(Name)` instead of `FnName`; that mismatch is risky for illegal/operator names. As in other mutable-variable examples, assignment uses unchecked `static_cast` to `VariableExprAST*`.
