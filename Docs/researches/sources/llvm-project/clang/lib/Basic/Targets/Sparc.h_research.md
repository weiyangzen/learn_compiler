# Research: sources/llvm-project/clang/lib/Basic/Targets/Sparc.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Sparc.h`
Defines the shared SPARC base plus V8/V8el/V9 subclasses, storing only `SoftFloat` and CPU kind/generation state while constructors establish OS-dependent type models, long-double alignment, and atomic widths. Important hooks are `handleTargetFeatures` for `+soft-float`, basic asm constraint acceptance, CPU validation/fill/set helpers, and V9-specific CPU filtering. Integration-wise this is a modest target model; risks are the explicit FIXME stubs for builtins/clobbers/constraint completeness and the fact that some constructor choices depend on the current CPU generation, so late CPU changes are worth tracing carefully.
