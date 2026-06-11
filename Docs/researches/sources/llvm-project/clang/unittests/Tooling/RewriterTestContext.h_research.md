# Research: sources/llvm-project/clang/unittests/Tooling/RewriterTestContext.h

Source group: `group-006130-ce1a87466666`
Grouped report: `Docs/researches/groups/group-006130-ce1a87466666_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RewriterTestContext.h`
- Purpose: reusable test harness that assembles diagnostics, virtual/real filesystems, `FileManager`, `SourceManager`, and `Rewriter`.
- Important symbols/configuration: `RewriterDiagnosticConsumer` counts and prints diagnostics without depending on `clangFrontend`; `RewriterTestContext` overlays an in-memory VFS on top of the real filesystem, supports both `createInMemoryFile()` and `createOnDiskFile()`, exposes `getLocation()`, `getRewrittenText()`, and `getFileContentFromDisk()`.
- Dependencies: Clang basic/source/rewrite components plus LLVM filesystem/path/VFS utilities.
- Integration role: foundational fixture for multiple tooling unit tests, ensuring a uniform edit environment and making source-location-based tests cheap to write.
- Risks: temp files are tracked but not cleaned up here; `createOnDiskFile()` duplicates logic called out by a FIXME; `getFileContentFromDisk()` bypasses cached `FileEntry` state intentionally, which hints at potential stale-descriptor pitfalls in rewrite tests.
- Study notes: this file shows the minimum infrastructure required to unit-test source edits without a full compiler frontend pipeline.
