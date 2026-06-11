# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYSelectionDAGInfo.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSelectionDAGInfo.h`
- Purpose: declaration of the target `SelectionDAGTargetInfo` wrapper and the generated SDNode enum export.
- Important symbols/configuration: includes `GET_SDNODE_ENUM` before `CSKYGenSDNodeInfo.inc`.
- Dependencies: consumed by subtarget construction and any code referring to generated CSKY DAG node IDs.
- Integration role: exposes the generated node namespace to the rest of the backend.
- Risks: none locally.
- Study notes: the include order matters because the generated file serves two purposes here and in the `.cpp`.
