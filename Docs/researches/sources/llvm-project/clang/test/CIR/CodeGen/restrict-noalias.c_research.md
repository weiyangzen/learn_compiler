# Research: sources/llvm-project/clang/test/CIR/CodeGen/restrict-noalias.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/restrict-noalias.c`
Purpose: checks how `restrict` maps to parameter attributes and that those attributes are not propagated onto callee operands where OGCG would not. Important symbols are `user_func`, builtin `printf`, and `llvm.noalias`/`llvm.noundef` on function parameters vs call operands. Integration role: this guards CIR’s function-signature and call-site attribute policy against OGCG behavior. Risks/study notes: builtins are a special case; the test explicitly requires noalias on the caller parameter but not on the call to `printf`.
