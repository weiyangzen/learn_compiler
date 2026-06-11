# Research: sources/llvm-project/clang/test/CodeGen/arm-pcs.c

Source group: `group-005748-98278b39ece2`
Grouped report: `Docs/researches/groups/group-005748-98278b39ece2_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-pcs.c`
- Purpose: verifies `pcs("aapcs")` and `pcs("aapcs-vfp")` on function pointer types produce the expected ARM LLVM calling conventions at call sites.
- Important symbols/configuration: typedefs `aapcs_fn` and `aapcs_vfp_fn`; global `bar` of type `aapcs_fn`; `foo` takes `aapcs_vfp_fn baz` and returns `bar() + baz()`.
- Dependencies and integration role: `RUN` targets `arm-none-linux-gnueabi`; `REQUIRES: arm-registered-target`. `FileCheck` expects one `arm_aapcscc` call and one `arm_aapcs_vfpcc` call inside `foo`, proving convention metadata survives through typedefs, globals, parameters, and indirect calls.
- Risks: small source, but it exercises ABI-sensitive type attribution. Regressions would likely show up as lost or homogenized calling conventions on indirect calls.
- Study notes: this is a good minimal example of testing call-convention lowering without needing any body logic beyond two calls and an addition.
