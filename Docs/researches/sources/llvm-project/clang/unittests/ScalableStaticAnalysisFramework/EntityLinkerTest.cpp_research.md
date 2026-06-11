# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/EntityLinkerTest.cpp

Source group: `group-006126-62e334545217`
Grouped report: `Docs/researches/groups/group-006126-62e334545217_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/EntityLinkerTest.cpp`
- Purpose: high-coverage unit tests for `EntityLinker`, especially TU-to-LU entity renaming, linkage preservation, summary-data patching, duplicate TU rejection, and a prior internal-linkage crash case.
- Important symbols: `MockEntitySummaryEncoding` overrides `EntitySummaryEncoding::patch()` and records the resolution map; `EntityLinkerTest` helpers build `TUSummaryEncoding`, insert `EntityId`/`EntityLinkage`, and attach mock summary payloads. Custom gMock matchers validate `EntityIdTable`, linkage table, and patched summary data.
- Dependencies: `EntityLinker`, `TUSummaryEncoding`, `LUSummaryEncoding`, `EntityIdTable`, `EntityName`, `EntityLinkage`, `SummaryName`, plus `TestFixture` accessors like `getData`, `getIdTable`, `getLinkageTable`.
- Integration role: documents the linker contract visible from tests: `None`/`Internal` linkage entities become TU-qualified inside the LU namespace, `External` linkage entities merge into the LU namespace, and every linked summary gets patched with the TU-to-LU resolution map.
- Risks: tests rely on exact namespace construction and exact overwrite/drop behavior for duplicate external entities; if linker merge policy changes, many assertions break. `static_cast` to `MockEntitySummaryEncoding` assumes the inserted test payload type exactly matches.
- Study notes: the two-TU test is the best behavioral spec; the final crash regression test isolates empty-suffix internal symbols with identical USRs across TUs and asserts they must remain distinct.
