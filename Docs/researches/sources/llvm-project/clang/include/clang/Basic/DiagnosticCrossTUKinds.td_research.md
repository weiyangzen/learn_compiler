# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticCrossTUKinds.td

Source group: `group-004788-a46a4883299c`
Grouped report: `Docs/researches/groups/group-004788-a46a4883299c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCrossTUKinds.td`
- Purpose: TableGen diagnostics for CTU index parsing, invocation-list parsing, AST import compatibility, and import-threshold remarks.
- Important symbols/config: `let Component = "CrossTU"`; notable diagnostics include `err_ctu_error_opening`, parse-format errors for index/YAML invocation lists, `warn_ctu_incompat_triple`, `warn_ctu_incompat_lang`, and both warning/error forms of import failure.
- Dependencies/integration: depends on warning groups `CrossTU` and `CrossTURemarks`; messages assume specific external file formats (`<USR-Length>:<USR> <File-Path>`, YAML mapping syntax).
- Risks/study notes: format strings document file-format contracts inline, so they double as user-facing spec fragments. Any format drift in CTU tooling must update these diagnostics to stay accurate.
