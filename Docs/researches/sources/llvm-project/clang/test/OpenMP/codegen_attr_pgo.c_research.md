# Research: sources/llvm-project/clang/test/OpenMP/codegen_attr_pgo.c

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/codegen_attr_pgo.c`
Purpose: verifies attribute propagation from sample-profile use into OpenMP outlined functions. The only user symbol is `sub`, but the asserted artifact is attribute `"sample-profile-suffix-elision-policy"="selected"` on `sub.omp_outlined`. Dependencies are `-fprofile-sample-use=prof`, disabled LLVM passes, and OpenMP `parallel for` outlining. Integration role: confirms profile-guided codegen attributes are preserved when loops are outlined for runtime execution. Study note: this is a narrow attribute-plumbing test rather than a behavioral OpenMP test.
