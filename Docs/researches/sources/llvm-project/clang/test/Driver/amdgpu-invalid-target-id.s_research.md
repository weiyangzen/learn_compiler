# Research: sources/llvm-project/clang/test/Driver/amdgpu-invalid-target-id.s

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/amdgpu-invalid-target-id.s`
Purpose: negative tests for malformed AMDGPU target IDs in `-mcpu=...`, covering missing separators, duplicated features, unknown features, unsupported feature/arch combos, and malformed colons/signs. Integration role: validates target-ID parser diagnostics at the driver front end. Risk is low beyond exact error text.
