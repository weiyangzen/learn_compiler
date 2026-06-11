# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYSelectionDAGInfo.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSelectionDAGInfo.cpp`
- Purpose: constructs the target-specific `SelectionDAGGenTargetInfo` wrapper using generated SDNode descriptors.
- Important symbols/configuration: `CSKYSelectionDAGInfo()` initializes with `CSKYGenSDNodeInfo`; destructor is defaulted.
- Dependencies: generated include `CSKYGenSDNodeInfo.inc`.
- Integration role: supplies target DAG node metadata to the broader SelectionDAG framework and is owned by `CSKYSubtarget`.
- Risks: minimal in this file; any real behavior lives in generated tables and target lowering code.
- Study notes: mostly boilerplate, but it confirms this backend uses generated SDNode info rather than custom DAG target-info hooks.
