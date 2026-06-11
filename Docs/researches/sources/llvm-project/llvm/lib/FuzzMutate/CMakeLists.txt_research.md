# Research: sources/llvm-project/llvm/lib/FuzzMutate/CMakeLists.txt

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/FuzzMutate/CMakeLists.txt`
- Purpose: defines two LLVM libraries for fuzzing support, split between a CLI-only helper layer and IR-aware mutation logic.
- Important configuration:
  - `LLVMFuzzerCLI` builds from `FuzzerCLI.cpp`, marked `PARTIAL_SOURCES_INTENDED`, with only `Support` and `TargetParser` link components.
  - `LLVMFuzzMutate` builds the IR mutator stack from `IRMutator.cpp`, `OpDescriptor.cpp`, `Operations.cpp`, and `RandomIRBuilder.cpp`.
  - `LLVMFuzzMutate` depends on `intrinsics_gen`, indicating generated intrinsic metadata is required at build time.
- Dependencies: the mutator library links core IR/bitcode/analysis/transform pieces (`Analysis`, `BitReader`, `BitWriter`, `Core`, `Scalar`, `Support`, `TargetParser`, `TransformUtils`).
- Integration role: this file enforces the architectural split that lets frontends use CLI parsing without pulling in LLVM IR machinery, while IR fuzzers link the heavier mutation engine.
- Risks: linkage choices are ABI-relevant; changing components can drag in unwanted dylib dependencies or break generated-intrinsics assumptions.
- Study notes: the “generic helper” comment is important context for why CLI code is isolated from IR libraries.
