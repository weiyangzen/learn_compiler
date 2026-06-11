# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-uuidof.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-uuidof.cpp`
Purpose: broad `__uuidof` codegen test for GUID constant emission, references/pointers to GUIDs, `_uuidof(0)`, static initialization, and alternate `_GUID` definitions. Important configuration is `DEFINE_GUID`, `BRACKET_ATTRIB`, `WRONG_GUID`, plus globals like `thing`, `g`, `const_init`, `gr`, `gp`, `cp`, `zeroiid`. Dependencies/integration: covers both value materialization into `_GUID` objects and canonical linkonce GUID globals on Linux triples with MS extensions. Risks/study notes: distinguishes constant-init from memcpy-based runtime init; wrong `_GUID` shape intentionally degrades to zeroinit/runtime copy behavior.
