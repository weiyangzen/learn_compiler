# Research: sources/llvm-project/llvm/lib/Frontend/OpenMP/CMakeLists.txt

Source group: `group-006341-544791d4ed17`
Grouped report: `Docs/researches/groups/group-006341-544791d4ed17_research.md`

## `sources/llvm-project/llvm/lib/Frontend/OpenMP/CMakeLists.txt`

- Purpose: defines the `LLVMFrontendOpenMP` component library and its build graph.
- Important configuration:
  - Sources: `OMP.cpp`, `OMPContext.cpp`, `OMPIRBuilder.cpp`, `DirectiveNameParser.cpp`.
  - Generated dependencies: `intrinsics_gen`, `omp_gen`.
  - `LINK_COMPONENTS` includes `Core`, `Support`, `TargetParser`, `TransformUtils`, `Analysis`, `Demangle`, `MC`, `Scalar`, `BitReader`, `FrontendOffloading`, `FrontendAtomic`, `FrontendDirective`.
- Dependencies/integration:
  - This is a broader frontend library than OpenACC, tying together directive semantics, context matching, IR building, offloading, and demangling.
  - `FrontendOffloading` linkage matches the offloading utilities seen elsewhere and signals OpenMP device/runtime integration.
- Risks:
  - The dependency surface is large; link-order/component changes can ripple widely.
  - Generated `omp_gen` likely supplies directive/clause tables used heavily by `OMP.cpp` and `OMPContext.cpp`.
- Study notes:
  - The library boundary is meaningful: OpenMP frontend logic depends not just on parsing metadata but on IR construction and offloading support.
