# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/predicates.c

Source group: `group-005741-c7660812f84d`
Grouped report: `Docs/researches/groups/group-005741-c7660812f84d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/predicates.c`
This file covers standalone predicate construction and predicate-based vector selection. It is compiled with `+mve.fp` and normalized with `mem2reg,sroa,early-cse`, which helps expose compact predicate IR patterns.

The first group, `test_vctp{8,16,32,64}q` and `_m` variants, checks tail-predicate generation. `vctp*` lowers to `llvm.arm.mve.vctp*`, then converts the boolean vector back to packed predicate bits with `llvm.arm.mve.pred.v2i.*`, truncated to `i16`. The `_m` variants first unpack the incoming predicate with `llvm.arm.mve.pred.i2v.*`, AND it with the tail predicate, then repack. `test_vpnot` is a simple bitwise `xor i16, -1`, showing predicate negation is represented directly on the packed 16-bit form. The `vpselq_*` family lowers to vector `select`; for 64-bit lane types the test checks a bitcast to `<4 x i32>`, selection there, then bitcast back.

Dependencies are `<arm_mve.h>` plus LLVM MVE predicate pack/unpack intrinsics. Integration role: this file verifies the bridge between C-visible `mve_pred16_t` and LLVM boolean vector masks, and it shows how predicate-controlled data movement becomes standard IR `select`. Risks: `vpselq_*64` relies on a specific 32-bit chunking strategy in IR rather than a 2-lane boolean mask, so representation changes could require test updates.

Study notes: this is the clearest file for understanding packed-predicate representation. It also shows that predicate algebra sometimes happens on packed `i16` values (`vpnot`) and sometimes on unpacked `<N x i1>` masks (`vctp*_m`, `vpselq_*`).
