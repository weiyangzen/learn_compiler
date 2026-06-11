# Research: sources/llvm-project/clang/unittests/Driver/SanitizerArgsTest.cpp

Source group: `group-006116-e8ecf8755225`
Grouped report: `Docs/researches/groups/group-006116-e8ecf8755225_research.md`

## `sources/llvm-project/clang/unittests/Driver/SanitizerArgsTest.cpp`
- Purpose: verifies driver argument synthesis for sanitizer ignorelists and XRay list files.
- Important symbols: `SanitizerArgsTest::emulateSingleCompilation` builds a one-command compilation using an in-memory FS; `Ignorelists` checks automatic addition of resource-dir-based ASan system ignorelists plus user ignorelists; `XRayLists` checks pass-through of existing allow/ignore/attr files.
- Dependencies/integration: uses real `Driver` job construction and inspects produced `Command` arguments with gmock matchers.
- Risks/study notes: tests are filesystem-presence-sensitive by design; the driver only forwards list arguments when files exist in the supplied VFS.
