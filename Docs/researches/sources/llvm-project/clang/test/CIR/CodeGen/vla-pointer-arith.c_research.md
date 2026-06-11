# Research: sources/llvm-project/clang/test/CIR/CodeGen/vla-pointer-arith.c

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vla-pointer-arith.c`
Purpose: targeted test for pointer arithmetic on pointers-to-VLA types.

Important symbols/configuration: `test_vla_ptr_add`, `test_vla_ptr_inc`, `test_vla_ptr_dec`. CIR computes the runtime row width from `n`, scales the index, and uses `cir.ptr_stride`; LLVM/OGCG lower that to `getelementptr` on the flattened element type with runtime-scaled offsets.

Dependencies/integration role: depends on correct VLA size materialization and pointer arithmetic lowering. It is a narrow regression suite for the interaction between type-based VLA semantics and element-wise pointer math.

Risks: signedness handling is explicit and easy to regress. Addition/inc use unsigned VLA sizes; decrement converts to signed and negates before `cir.ptr_stride`. Any change to cast policy or VLA pointer representation will alter these checks.

Study notes: the key semantic point is that `int (*p)[n]` arithmetic is lowered as scaling by `n` elements, not by a compile-time array type. `test_vla_ptr_dec` is the best example of CIR preserving negative stride explicitly.
