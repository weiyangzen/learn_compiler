# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/pipeline.json

## Purpose

This file defines POWER8 raw PMU events focused on pipeline progress, completion stalls, dispatch state, run cycles, and basic load/store pipeline behavior. It is smaller and more focused than `other.json`, with 58 records that describe events useful for CPI analysis and front-end/back-end pipeline diagnosis.

The file is especially important for completion-stall and run-state metrics because it provides core counters such as cycles, completed instructions, stall reasons, dispatch holds, LSU rejects, and SMT-mode run cycles.

## Important APIs/data structures

Each record is a raw PMU event object with:

- `EventCode`: POWER8 hardware event selector in hexadecimal string form.
- `EventName`: `PM_*` event symbol.
- `BriefDescription`: concise event meaning.
- `PublicDescription`: longer user-facing text when supplied.

Important event groups include:

- completion and dispatch progress: `PM_1PLUS_PPC_CMPL`, `PM_1PLUS_PPC_DISP`, `PM_RUN_INST_CMPL`, `PM_DISP_HELD`, `PM_PROBE_NOP_DISP`.
- stall reasons: `PM_CMPLU_STALL`, `PM_CMPLU_STALL_BRU`, `PM_CMPLU_STALL_LSU`, `PM_CMPLU_STALL_DCACHE_MISS`, `PM_CMPLU_STALL_DMISS_L2L3`, `PM_CMPLU_STALL_DMISS_L3MISS`, `PM_CMPLU_STALL_FXU`, `PM_CMPLU_STALL_THRD`, and related subcategories.
- run and privilege cycles: `PM_CYC`, `PM_RUN_CYC`, `PM_ANY_THRD_RUN_CYC`, `PM_HV_CYC`, `PM_RUN_CYC_ST_MODE`, `PM_RUN_CYC_SMT2_MODE`, `PM_RUN_CYC_SMT4_MODE`.
- LSU and memory pipeline events: `PM_LD_CMPL`, `PM_ST_CMPL`, `PM_LSU_FIN`, `PM_ST_FWD`, `PM_LSU_REJECT_*`, `PM_LD_L3MISS_PEND_CYC`, `PM_TABLEWALK_CYC`.
- synchronization and transactional state: `PM_CMPLU_STALL_HWSYNC`, `PM_CMPLU_STALL_LWSYNC`, `PM_TM_TRANS_RUN_CYC`, `PM_TM_TX_PASS_RUN_CYC`.

## Control flow

The file has no procedural control flow. Its data flow through perf is:

1. POWER8 event generation loads these event records.
2. perf exposes each `EventName` as a selectable hardware event.
3. users and metrics select pipeline events by name.
4. perf programs the corresponding `EventCode` values and reports counts.
5. higher-level metrics divide these counts by completed instructions or cycles to derive CPI and utilization views.

The logical flow represented by the events follows processor execution stages: dispatch, issue/LSU activity, completion, stalls, flushes, and run-cycle accounting.

## Dependencies

The file depends on the POWER8 PMU encoding contract for each `EventCode`. It also depends on perf's JSON event parser and generated event database preserving the event symbols exactly.

`metrics.json` depends heavily on this file for CPI and pipeline-derived formulas. Examples include `PM_RUN_INST_CMPL`, `PM_CMPLU_STALL_*`, `PM_LSU_REJECT_*`, `PM_ST_FWD`, `PM_LD_CMPL`, `PM_RUN_CYC`, and `PM_TABLEWALK_CYC`.

## Integration points

This file is integrated with perf as the raw-event source for POWER8 pipeline diagnostics. It supports:

- `perf stat` collection of cycle, run-cycle, completed-instruction, stall, load, store, and synchronization events.
- CPI breakdown metrics in `metrics.json`, especially completion stalls and LSU-related stall attribution.
- pipeline health analysis across single-thread and SMT modes through `PM_RUN_CYC_ST_MODE`, `PM_RUN_CYC_SMT2_MODE`, and `PM_RUN_CYC_SMT4_MODE`.
- basic validation that POWER8 workloads are making progress through dispatch and completion counters.

## Risks

Many events describe closely related stall causes, and some are subcategories of broader stall events. Derived metrics can double-count or produce misleading residual categories if the architectural relationship between parent and child counters is misunderstood.

The file includes mode-sensitive counters such as SMT run cycles and hypervisor cycles. Those counts may be valid but easy to misinterpret outside the relevant execution mode. Some descriptions are short or empty in `PublicDescription`, which shifts interpretive burden to external architecture documentation.

As with all raw PMU tables, JSON validation cannot prove that the hexadecimal event code is correct. Errors in `PM_RUN_INST_CMPL` or `PM_CYC` would have unusually broad impact because many metrics use them as denominators or baselines.

## Test/build signals

Useful validation signals include:

- the file parses as valid JSON and all 58 records include the expected raw-event fields.
- perf event-table generation accepts every `EventCode`.
- `perf list` exposes representative pipeline events such as `PM_CYC`, `PM_RUN_CYC`, `PM_RUN_INST_CMPL`, and `PM_CMPLU_STALL`.
- CPI metrics in `metrics.json` resolve all pipeline event symbols.
- simple `perf stat` runs can collect cycles, completed instructions, completion stalls, and load/store completion counters without unsupported-event errors on POWER8.
