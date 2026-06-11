# Research: sources/llvm-project/clang/lib/CodeGen/SanitizerHandler.h

Source group: `group-004892-dbd101a5e4c7`
Grouped report: `Docs/researches/groups/group-004892-dbd101a5e4c7_research.md`

## `sources/llvm-project/clang/lib/CodeGen/SanitizerHandler.h`
- Purpose: defines the internal enum of sanitizer handler kinds used by codegen/runtime trap plumbing.
- Important symbols/configuration: `LIST_SANITIZER_CHECKS` macro table is the source of truth for handler enum name, runtime identifier stem, version, and human-readable trap message; `enum SanitizerHandler` is generated from it.
- Integration role: centralizes sanitizer check taxonomy so other code can stay table-driven and keep enum values/messages/runtime names synchronized.
- Dependencies: macro expansion only; no runtime code here.
- Risks: macro-list edits are high-impact because they affect enum ordering, names, and likely generated runtime symbol selection elsewhere. `BoundsSafety` intentionally has an empty message and special semantics.
- Study notes: treat this as an X-macro definition file more than a normal header.
