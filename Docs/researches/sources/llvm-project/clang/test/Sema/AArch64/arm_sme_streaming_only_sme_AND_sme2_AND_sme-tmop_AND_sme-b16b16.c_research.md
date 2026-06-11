# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-b16b16.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-b16b16.c`
A compact BF16 ZA16 tmop guard test enabled by `+sme-b16b16 +sme-tmop +sme2`. It checks overloaded `svtmopa_lane_za16` and typed `svtmopa_lane_za16_bf16_bf16`, both requiring `__arm_streaming` and ZA state. The file’s purpose is feature partitioning: confirm that BF16 tmop forms are separately gated from the generic ZA32 set. Integration is straightforward Sema regression coverage with `-verify=streaming-guard`. Main risk is sparse operand coverage; only one lane value and one operand shape are exercised.
