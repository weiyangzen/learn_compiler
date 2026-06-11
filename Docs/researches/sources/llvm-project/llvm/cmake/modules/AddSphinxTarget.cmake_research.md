# Research: sources/llvm-project/llvm/cmake/modules/AddSphinxTarget.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/AddSphinxTarget.cmake`
- Purpose: enables a top-level `sphinx` target and defines `add_sphinx_target` to build project docs with Sphinx builders like `html` and `man`.
- Important symbols/configuration: `LLVM_ENABLE_SPHINX`, `LLVM_BUILD_DOCS`, `SPHINX_WARNINGS_AS_ERRORS`, `LLVM_VERSION_SUFFIX`; generated target name `docs-<project>-<builder>`; build dirs `${builder}` and `_doctrees-<project>-<builder>`.
- Dependencies/integration: requires `FindSphinx`; uses `GNUInstallDirs`, `get_subproject_title`, `add_llvm_install_targets`; can inject environment variables via `ENV_VARS`.
- Risks/study notes: installation logic only handles `man` and `html`; other builders warn but are not installed. Clean-file bookkeeping is careful about doctree duplication, so doc targets are intended to be incremental-safe.
