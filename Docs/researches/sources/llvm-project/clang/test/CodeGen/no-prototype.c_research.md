# Research: sources/llvm-project/clang/test/CodeGen/no-prototype.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-prototype.c`
Purpose: verifies that old-style no-prototype declarations become varargs IR declarations marked with `"no-prototype"`, while callers/callees defined with prototypes do not inherit that attribute.  
Important symbols/configuration: `int foo();`, callers `bar` and `baz`, wasm target requirement.  
Dependencies/integration: frontend type lowering to LLVM function types plus an explicit IR attribute for ABI-significant lack of prototype.  
Risks/study notes: Wasm-specific because no-prototype affects ABI/legalization there; useful for seeing that the attribute belongs on the declaration of `foo`, not on callers.
