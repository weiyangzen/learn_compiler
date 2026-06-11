# Research: sources/llvm-project/clang/lib/CodeGen/SanitizerMetadata.h

Source group: `group-004892-dbd101a5e4c7`
Grouped report: `Docs/researches/groups/group-004892-dbd101a5e4c7_research.md`

## `sources/llvm-project/clang/lib/CodeGen/SanitizerMetadata.h`
- Purpose: declares the small helper class that reports sanitizer metadata for globals.
- Important symbols/configuration: `SanitizerMetadata(CodeGenModule &CGM)`, two `reportGlobal` overloads, and `disableSanitizerForGlobal`.
- Integration role: lightweight façade around `CodeGenModule` for metadata emission decisions tied to source locations, `QualType`, and sanitizer masks.
- Dependencies: Clang type/source-location/sanitizer headers and LLVM forward declarations.
- Risks: copy/assignment are disabled, so it is intended as a short-lived helper bound to one `CodeGenModule`.
- Study notes: this header is straightforward; the `.cpp` contains all policy.
