# Research: sources/llvm-project/clang/include/clang/Tooling/DiagnosticsYaml.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/DiagnosticsYaml.h`
- YAML mapping traits for `FileByteRange`, `DiagnosticMessage`, `Diagnostic`, and `TranslationUnitDiagnostics`.
- Serialization flattens `DiagnosticMessage::Fix` into a vector of `Replacement`s and rebuilds the grouped map while deserializing; conflicts are reported to `llvm::errs()`.
- Risk note: conflict handling is explicitly “FIXME” quality, so deserializing overlapping fixes is lossy/error-prone.
