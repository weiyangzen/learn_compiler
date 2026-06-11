# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_private_codegen.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_private_codegen.cpp`
- Purpose: codegen regression test for `private(...)` on `teams distribute`, including target offload lowering, object construction/destruction, and lambda capture paths.
- Important symbols/configuration: `St` and template `S<T>` provide non-trivial constructors, copy ctor with default arg, conversion operator, and destructor; globals `g`, `g1`, `test`, `s_arr`, `var`, `t_var`; `LAMBDA` mode switches to a lambda-wrapped test; `CHECK1` targets PPC64LE, `CHECK3` i386, `CHECK9` lambda codegen.
- Dependencies: depends on `clang_cc1 -emit-llvm`, PCH replay, FileCheck, and OpenMP offload/runtime symbols such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, and generated outlined functions.
- Integration role: verifies ABI-relevant lowering of private scalars, arrays, objects, and references into outlined/team functions; confirms ctor loops for private arrays, destructor cleanup, local copies for references, and no `__kmpc`/`__tgt` calls in `-fopenmp-simd` mode.
- Risks: very brittle to IR shape, line numbers in generated offload symbol names, datalayout differences between 32/64-bit targets, and optimizer-independent codegen details.
- Study notes: the check lines show how `private(var)` for a reference becomes a private pointee object plus temporary pointer storage, and how lambdas preserve captured references while still privatizing local copies inside the outlined region.
