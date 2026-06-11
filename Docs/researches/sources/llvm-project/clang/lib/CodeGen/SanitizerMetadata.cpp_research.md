# Research: sources/llvm-project/clang/lib/CodeGen/SanitizerMetadata.cpp

Source group: `group-004892-dbd101a5e4c7`
Grouped report: `Docs/researches/groups/group-004892-dbd101a5e4c7_research.md`

## `sources/llvm-project/clang/lib/CodeGen/SanitizerMetadata.cpp`
- Purpose: emits LLVM sanitizer metadata for globals and registers type-sanitizer global/type associations.
- Important symbols/configuration: `SanitizerMetadata::reportGlobal` populates `llvm::GlobalVariable::SanitizerMetadata`; helper functions expand address/kernel-address masks and detect relevant sanitizer families.
- Integration role: `CodeGenModule` uses this to mark globals for ASan/HWASan/MemTag/TypeSan-aware instrumentation passes and runtime behavior.
- Dependencies: `CodeGenModule`, `SanitizerSet`/`SanitizerKind`, `NoSanitize` attributes, TBAA type info, LLVM named metadata (`llvm.tysan.globals`).
- Notable behavior: honors both command-line sanitizer set and per-decl `NoSanitize`/`DisableSanitizerInstrumentation`; marks dynamic-initialization globals specially for ASan; TypeSan metadata is skipped for char-like TBAA or incomplete/external definitions.
- Risks: mask expansion intentionally couples `Address` and `KernelAddress`, which is subtle. Duplicate TypeSan metadata is avoided by probing for an existing `MDNode`, so metadata identity semantics matter. Globals with incomplete/external types suppress `Type` handling until the defining site.
- Study notes: the file is narrowly scoped to globals, not per-instruction metadata. The main thing to track is how source-level suppression attributes become LLVM `SanitizerMetadata` bits.
