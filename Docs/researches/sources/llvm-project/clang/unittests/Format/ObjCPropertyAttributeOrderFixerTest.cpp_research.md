# Research: sources/llvm-project/clang/unittests/Format/ObjCPropertyAttributeOrderFixerTest.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/ObjCPropertyAttributeOrderFixerTest.cpp`
- Purpose: exercises Objective-C `@property(...)` attribute reordering and configuration parsing for `ObjCPropertyAttributeOrder`.
- Important symbols/config: `ObjCPropertyAttributeOrderFixerTest : FormatTestBase`; macros `CHECK_PARSE` / `FAIL_PARSE`; `Style.Language = LK_ObjC`; `Style.ObjCPropertyAttributeOrder = {...}`; helper `annotate(...)` via `TestLexer`.
- Coverage highlights: parser acceptance of configured attribute lists, stable reordering of known attributes, attributes with values (`getter=...`), unspecified attributes moved to the back, duplicate attributes preserved best-effort, macro-definition contexts, all known built-in ObjC property attributes, and “do not reorder when comments are present”.
- Dependencies: formatter fixer header `ObjCPropertyAttributeOrderFixer.h`, `FormatTestBase.h`, `TestLexer.h`, allocator/buffer plumbing for tokenization.
- Integration role: validates both YAML-style configuration ingestion and token-level rewrite behavior of a specialized Objective-C formatting pass.
- Risks: behavior intentionally stops when comments appear around attributes, so comment-heavy properties may remain inconsistent; tests show best-effort handling for duplicates rather than strict normalization.
- Study notes: ordering is explicitly user-configured, not hardcoded; stable treatment of unknown attributes matters because the fixer must preserve source meaning in extension-heavy Objective-C codebases.
