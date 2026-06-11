# Research: sources/llvm-project/clang/tools/clang-format/ClangFormat.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-format/ClangFormat.cpp`
Purpose: full standalone formatter driver for files/stdin, range formatting, XML replacement output, dry-run diagnostics, config dumping, and ignore-file handling. Important symbols/config: many `cl::opt`s, `fillRanges`, `format`, `dumpConfig`, `isIgnored`, `createInMemoryFile`, `outputXML`, and `ClangFormatDiagConsumer`; style resolution comes from `getStyle`, then `sortIncludes`, `reformat`, and `tooling::applyAllReplacements`. Dependencies/integration: bridges filesystem/input handling to `clang::format` library APIs, editor integrations depend on its `--cursor` JSON header behavior, and `.clang-format-ignore` matching uses internal `matchFilePath`. Risks/study notes: substantial hand-managed CLI validation and file/encoding logic; `.clang-format-ignore` caching is directory-sensitive global state; `Files` list reporting looks off by one; JSON formatting injects `"x = "` as a parsing trick, which is important for downstream dry-run/output semantics.
