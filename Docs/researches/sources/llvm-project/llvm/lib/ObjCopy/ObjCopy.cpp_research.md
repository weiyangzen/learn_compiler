# Research: sources/llvm-project/llvm/lib/ObjCopy/ObjCopy.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/ObjCopy.cpp`
- Purpose: top-level format dispatcher for `objcopy::executeObjcopyOnBinary`.
- Important symbols: chained `dyn_cast` dispatch to ELF, COFF, Mach-O, Mach-O universal, Wasm, XCOFF, and DXContainer handlers; per-format config extraction through `MultiFormatConfig`.
- Dependencies/integration: central bridge between generic `object::Binary` parsing and format-specific objcopy backends.
- Risks/study notes: unsupported formats fail with `invalid_file_type`; all behavior beyond dispatch is delegated, so config/type mismatches surface here first.
