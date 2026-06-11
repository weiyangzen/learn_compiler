# Research: sources/llvm-project/clang/test/Analysis/lit.local.cfg

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/lit.local.cfg`
- Purpose: local lit configuration for the `clang/test/Analysis` directory.
- Important configuration: switches tests to `ShTest(execute_external)`, defines `%normalize_plist` to strip unstable plist lines, and marks the suite unsupported when `clang_staticanalyzer` is absent.
- Dependencies: `lit.formats` and outer `config.root`.
- Integration role: stabilizes output-based analyzer tests, especially plist diffs.
- Risks/study notes: normalization removes version and absolute-path noise; SARIF normalization is delegated elsewhere, so plist and SARIF paths are intentionally split.
