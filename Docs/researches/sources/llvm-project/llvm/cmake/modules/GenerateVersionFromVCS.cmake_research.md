# Research: sources/llvm-project/llvm/cmake/modules/GenerateVersionFromVCS.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/GenerateVersionFromVCS.cmake`
- Purpose: script-mode generator that writes preprocessor macros describing repository URL/revision into a header.
- Important symbols/configuration: inputs `NAMES`, `<NAME>_SOURCE_DIR`, `HEADER_FILE`; optional overrides `LLVM_FORCE_VC_REVISION`, `LLVM_FORCE_VC_REPOSITORY`, `<NAME>_VC_REPOSITORY`, `<NAME>_VC_REVISION`; emitted macros `<NAME>_REVISION` and `<NAME>_REPOSITORY`.
- Dependencies/integration: extends `CMAKE_MODULE_PATH` with its own directory and includes `VersionFromVCS`; calls `get_source_info(...)`; writes to `HEADER_FILE.tmp` then `copy_if_different`.
- Risks/study notes: state from one loop iteration is not explicitly cleared, so the fallback precedence should be read carefully if only one of revision/repository is forced. It is robust against unnecessary rebuild churn because the final header is only replaced on content changes.
