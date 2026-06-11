# Research: sources/llvm-project/clang/lib/Basic/CodeGenOptions.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Basic/CodeGenOptions.cpp`
Constructor/reset logic for `CodeGenOptions`.

Important symbols:
- `CodeGenOptions::CodeGenOptions()` initializes all options from `CodeGenOptions.def` and sets default `RelocationModel` to `llvm::Reloc::PIC_`.
- `resetNonModularOptions(StringRef ModuleFormat)` resets options based on compatibility categories from generated option-definition files, with special handling for debug options in raw PCM/module contexts.

Dependencies/integration:
- Driven by generated `CodeGenOptions.def` and `DebugOptions.def`.
- Used to scrub non-modular state when reusing codegen settings for modules.

Risks/study notes:
- Behavior depends on `CompatibilityKind` metadata in generated defs.
- The `raw` module-format branch is a narrow but important semantic exception.
