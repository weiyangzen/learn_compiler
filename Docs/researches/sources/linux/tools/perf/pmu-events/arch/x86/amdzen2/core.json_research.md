# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/core.json

## Purpose
Defines 22 AMD Zen 2 core events for retired instructions/ops/branches, branch mispredict classes, serialization, return stack behavior, decoder/op-cache dispatch, dispatch stalls, and cycles not in halt.

## Important APIs/data structures
The top-level structure is a JSON array with 22 entries. 22 entries define raw PMU aliases with `EventName`; representative names include `ex_ret_instr`, `ex_ret_cops`, `ex_ret_brn`, `ex_ret_brn_misp`, `ex_ret_brn_tkn`, `ex_ret_brn_tkn_misp`, `ex_ret_brn_far`, `ex_ret_brn_resync`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf loads these event objects as direct aliases for the Zen 2 core PMU. They are available directly and as dependencies for derived metrics.

## Dependencies
Depends on Zen 2 core PMU encodings. recommended.json uses ex_ret_brn and ex_ret_brn_misp for branch_misprediction_ratio, and other metrics may normalize against core execution events.

## Integration points
Provides core execution and retirement signals that anchor Zen 2 performance analysis.

## Risks
Retirement, dispatch, and cycle-not-halted counters represent different pipeline stages. Conflating retired ops with instructions or dispatched ops can distort IPC-like interpretations.

## Test/build signals
JSON parse and perf list alias generation are build signals. Runtime smoke tests should include ex_ret_instr, ex_ret_cops, ex_ret_brn*, de_dis_uop_queue_empty_di0, and ls_not_halted_cyc where applicable.
