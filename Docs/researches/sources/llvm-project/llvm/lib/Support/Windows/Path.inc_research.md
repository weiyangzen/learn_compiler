# Research: sources/llvm-project/llvm/lib/Support/Windows/Path.inc

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/Path.inc`
- Purpose: the main Windows `sys::fs`/`sys::path` implementation, covering path widening, long-path handling, status, links, deletion, rename, open/read, mmap, directory iteration, temp/home dirs, and UTF conversions.
- Important symbols/config: `widenPath`, long-path prefix helpers, `status`/`real_path`/`rename`/`remove`, `mapped_file_region`, directory iterator helpers, `openNativeFile*`, `is_local`, `readlink`, and `windows::{UTF8ToUTF16,UTF16ToUTF8}`.
- Dependencies/integration/risks/study notes: central dependency surface for higher layers like VFS and output backends; notable visible risks are Windows-specific retry/heuristic behavior (`rename` loops, `FlushFileBuffers` workaround, delete disposition on network files), reserved-name special cases, and complex long-path/reparse-point normalization logic.
