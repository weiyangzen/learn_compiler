# Research: sources/llvm-project/clang/test/TableGen/HLSLAttribute-errors.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/HLSLAttribute-errors.td`
Purpose: negative TableGen test for HLSL attribute spelling validation. It defines `HLSLSV_FAKE` with `HLSLAnnotation<"SV_Fake">` and expects the backend to reject uppercase usage. Integration role is schema validation of attribute metadata from `clang/Basic/Attr.td`.
