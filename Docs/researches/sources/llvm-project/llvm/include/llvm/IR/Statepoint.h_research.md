# Research: sources/llvm-project/llvm/include/llvm/IR/Statepoint.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Statepoint.h`
- Wrapper API for GC intrinsics, centered on `GCStatepointInst : CallBase`. Important symbols are `StatepointFlags`, operand-position constants (`IDPos`, `CalledFunctionPos`, etc.), bundle accessors for `gc_transition`, `deopt`, and `gc_live`, `getActualCalledFunction/Operand/ReturnType`, `getGCRelocates()`, and `StatepointDirectives` plus the attribute parsers.
- Dependencies include core IR headers (`Instructions.h`, `IntrinsicInst.h`, `Intrinsics.h`, `Attributes.h`) and operand-bundle support; integration role is turning the raw `experimental_gc_statepoint` calling convention into a typed API used by GC lowering, verification, and rewrite passes. Main risks are positional ABI brittleness, heavy reliance on `ConstantInt`/`FunctionType` assertions, and `getGCRelocates()`’s user scan/landing-pad scan behavior, which can legitimately return duplicates for one base/derived pair.
