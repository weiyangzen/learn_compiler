# Research: sources/llvm-project/clang/test/CIR/CodeGen/vector-ext-element.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vector-ext-element.cpp`
Purpose: extensive test of Clang ext-vector element/swizzle expressions in CIR, including scalar extraction, swizzle vectors, pointer bases, rvalue bases, lvalue stores through swizzles, and size-mismatched swizzle assignment.

Important symbols/configuration: typedefs `vi2`, `vi4`; functions like `element_expr_from_gl`, `element_expr_from_pointer`, `element_expr_from_rvalue_with_vec_result`, `array_subscript_expr_with_element_expr_base`, `store_src_dest_same_size`, `store_src_dest_not_same_size`, and `non_simple_base`. Core CIR ops are `cir.vec.extract`, `cir.vec.shuffle`, `cir.ptr_stride`, and ordinary vector `cir.add`.

Dependencies/integration: LLVM/OGCG lower to `extractelement`, `shufflevector`, and pointer GEPs. CIR keeps swizzle semantics explicit; for rvalue bases it materializes temporaries before extracting/shuffling, and for assignments it composes shuffle masks to merge new lanes with preserved old lanes.

Risks/study notes: the swizzle store tests are the most instructive. Same-size assignment is a straightforward rewrite; different-size assignment requires widening via poison lanes and then lane-selecting against the old destination vector. This file is a strong reference for ext-vector lvalue semantics.
