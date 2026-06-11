# Research: sources/llvm-project/clang/test/CodeGen/builtins-multiprecision.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-multiprecision.c`
- Purpose: validates Clang’s multiprecision add-with-carry and sub-with-borrow builtins across integer widths and target ABIs.
- Important setup: run on `i686`, `x86_64`, and `x86_64-mingw32` at `-O3`; `unsigned long` width is intentionally target-dependent.
- Important symbols: `test_addcb/addcs/addc/addcl/addcll` and `test_subcb/subcs/subc/subcl/subcll` check lowering to pairs of `llvm.uadd.with.overflow.*` or `llvm.usub.with.overflow.*`, combining the two overflow flags with `or` and storing carry-out through the pointer argument.
- Dependencies/integration: depends on LLVM overflow intrinsics, ABI-specific integer widths, and Clang builtin signatures for carry/borrow style arithmetic.
- Risks/study notes: these builtins return the arithmetic result and separately write carry/borrow, so the check pattern matters: first overflowed add/sub, second carry-in add/sub, then `or` of flags. `unsigned long` polymorphism is the main portability point.
