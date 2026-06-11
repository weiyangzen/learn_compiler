# Research: sources/llvm-project/clang/test/Driver/hip-spirv-backend-bindings.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hip-spirv-backend-bindings.c`
Purpose: verifies `-ccc-print-bindings` for HIP offload using the SPIR-V backend, with and without RDC and in offload-device-only mode. Important pipeline artifacts are `.hipi`, temporary/device `.bc`, packaged `.out`, `.hipfb`, host `.bc/.s/.o`, and linker-wrapper stages. Integration role: binding-level visibility into how the driver wires SPIR-V device compilation into host/offload flows. Study note: good companion to the phases and opt tests.
