# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sysregs-target.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sysregs-target.c`
Purpose: validates target-gated system-register ACLE intrinsics, especially the `d128`-only 128-bit system register operations. It checks both allowed and rejected uses.

Important symbols/configuration: `anytarget` uses always-available `__arm_rsr`, `__arm_wsr`, `__arm_rsr64`, `__arm_wsr64`, `__arm_rsrp`, `__arm_wsrp`; `d128target` is annotated `__attribute__((target("d128")))` and uses `__arm_rsr128`/`__arm_wsr128`; `notd128target` intentionally triggers `expected-error` for missing `d128`.

Dependencies/integration: depends on `<arm_acle.h>` and Clang’s per-function target feature enforcement. It exercises semantic checking more than IR pattern matching.

Risks/study notes: the file is a compact example of function-local target attributes unlocking otherwise-illegal builtins. The comment notes that all calls are valid under global `+d128`, so the main study point is attribute-scoped feature enablement.
