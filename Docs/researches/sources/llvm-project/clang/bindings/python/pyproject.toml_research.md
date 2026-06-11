# Research: sources/llvm-project/clang/bindings/python/pyproject.toml

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/pyproject.toml`
Purpose: packaging/build metadata for publishing the Python bindings as project `clang`. Important configuration: Hatchling + `hatch-vcs`, Python `>=3.8`, dynamic versioning from LLVM Git tags via `tag-pattern`, and generated `clang/_version.py`. Integration role: defines wheel/sdist build behavior independent of CMake-driven in-tree tests. Risks/study notes: version resolution depends on VCS metadata and parent-directory search, so source exports without Git context may need special handling.
