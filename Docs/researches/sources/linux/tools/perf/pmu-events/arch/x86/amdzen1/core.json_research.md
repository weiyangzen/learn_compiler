# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/core.json

## Purpose
Defines 21 AMD Zen 1 core execution events, including retired instructions, retired ops, branches, branch mispredicts, taken/far/resync branches, serialization, return-stack events, decoder empty cycles, dispatch stalls, and op-cache dispatch behavior.

## Important APIs/data structures
The top-level structure is a JSON array with 21 entries. 21 entries define raw PMU aliases with `EventName`; representative names include `ex_ret_instr`, `ex_ret_cops`, `ex_ret_brn`, `ex_ret_brn_misp`, `ex_ret_brn_tkn`, `ex_ret_brn_tkn_misp`, `ex_ret_brn_far`, `ex_ret_brn_resync`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf loads these objects as aliases for the Zen core PMU. They can be selected directly or used as operands in derived metrics.

## Dependencies
Depends on Zen 1 execution/retirement PMU encodings. recommended.json uses ex_ret_brn and ex_ret_brn_misp for branch_misprediction_ratio.

## Integration points
Provides the baseline retirement and branch counters for Zen 1 performance analysis and metric formulas.

## Risks
Retired instruction, retired ops, and branch-specific counters have different semantics; formulas must choose the denominator carefully. Decoder/op-cache events should not be treated as retirement counters.

## Test/build signals
JSON parsing and perf list alias generation are build checks. Runtime tests should verify ex_ret_instr, ex_ret_brn, and ex_ret_brn_misp under simple workloads.
