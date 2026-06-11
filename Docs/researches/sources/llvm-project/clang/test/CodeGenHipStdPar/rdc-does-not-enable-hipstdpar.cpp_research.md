# Research: sources/llvm-project/clang/test/CodeGenHipStdPar/rdc-does-not-enable-hipstdpar.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHipStdPar/rdc-does-not-enable-hipstdpar.cpp`
- Purpose: driver test that `-fgpu-rdc` suppresses eager `-amdgpu-enable-hipstdpar`.
- Key items: `clang -### --hipstdpar` command lines with and without `-fgpu-rdc`, `FileCheck` prefixes `NORDC` and `RDC`.
- Role/risk/study: protects whole-program optimization expectations for relocatable device code.
