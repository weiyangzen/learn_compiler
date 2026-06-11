# Research: sources/llvm-project/llvm/include/llvm/IR/LegacyPassManager.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/LegacyPassManager.h`
- Purpose: Small public facade for the legacy pass manager API used by tools and C bindings.
- Important symbols/configuration:
  - `legacy::PassManagerBase` exposes only virtual `add(Pass *)`; ownership transfers to the manager and callers must heap-allocate passes.
  - `legacy::PassManager` is module-oriented with `run(Module &)`.
  - `legacy::FunctionPassManager` is function-oriented with `run(Function &)`, plus explicit `doInitialization()`/`doFinalization()`.
  - Opaque implementation pointers (`PassManagerImpl *PM`, `FunctionPassManagerImpl *FPM`) hide the real scheduling machinery.
  - `debugPassSpecified()` lets code detect `-debug-pass` usage even when using the new PM.
- Dependencies: `Pass`, `Function`, `Module`, C binding wrapping macros.
- Integration role: Stable API surface above the much larger internal legacy PM infrastructure in `LegacyPassManagers.h`.
- Risks:
  - Ownership contract is easy to violate outside LLVM style (“must be allocated with `new`”).
  - This is explicitly legacy infrastructure; coexistence with the new PM can create mixed-mode behavior.
- Study notes: Treat this header as the external shim and read `LegacyPassManagers.h` for real scheduling/analysis invalidation details.
