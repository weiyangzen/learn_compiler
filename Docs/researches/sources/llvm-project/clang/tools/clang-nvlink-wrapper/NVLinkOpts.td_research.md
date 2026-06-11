# Research: sources/llvm-project/clang/tools/clang-nvlink-wrapper/NVLinkOpts.td

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-nvlink-wrapper/NVLinkOpts.td`
Purpose: TableGen CLI definition for `clang-nvlink-wrapper`, shaped to resemble lld/offload linker options. Important configuration: wrapper-only CUDA/tool paths, `-arch`, `-u`, LTO controls via `plugin-opt=*`, remarks plumbing, `--relocatable`, `--save-temps`, and dry-run/device-object assumptions. Dependencies: generates `NVLinkOpts.inc` for the wrapper. Integration role: gives Clang/offload drivers a stable option vocabulary across NVPTX and AMDGPU paths. Risks/study notes: many LTO controls are exposed only through `plugin-opt` spellings, so caller-side quoting/forwarding matters.
