# Research: sources/llvm-project/clang/include/clang/Tooling/Core/Diagnostic.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Core/Diagnostic.h`
- Defines source-manager-independent diagnostic transport structures for tooling/refactoring across TUs: `FileByteRange`, `DiagnosticMessage`, `Diagnostic`, and `TranslationUnitDiagnostics`.
- `DiagnosticMessage` carries primary text, file/offset, grouped fixes (`StringMap<Replacements>`), and extra ranges; `Diagnostic` adds name, severity, notes, and build directory.
- Integration role: serialization-friendly form consumed by YAML support and tools like clang-tidy/refactoring pipelines.
