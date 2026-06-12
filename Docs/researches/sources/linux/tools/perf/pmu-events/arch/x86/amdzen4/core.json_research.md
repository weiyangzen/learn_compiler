# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/core.json

## Purpose

This file defines Zen 4 core execution PMU events for perf. It covers core cycles, retired instructions and ops, fused instructions, microcode instructions and ops, divider activity, not-retired operation categories, interrupts, SMI reception, locks, cache flush and CPUID retirement, and tagged IBS op variants.

## Important APIs/Data Structures

The file is a JSON array of event descriptors using `EventName`, `EventCode`, `UMask`, and `BriefDescription`. Important names include `ls_not_halted_cyc`, `ls_not_halted_p0_cyc`, `ex_ret_instr`, `ex_ret_ops`, `ex_ret_fused_instr`, `ex_ret_ucode_instr`, `ex_ret_ucode_ops`, `ex_no_retire.*`, `ex_div_busy`, `ex_div_count`, and `ex_tagged_ibs_ops.*`.

## Control Flow

Perf's pmu-events generator converts the JSON records into aliases. Runtime control flow is handled by perf and the kernel PMU driver: a selected alias is resolved to an event code and mask, then programmed on a core counter.

## Dependencies

The file depends on AMD Zen 4 core PMU event definitions and perf's JSON event schema. Zen 4 pipeline metrics depend directly on `ls_not_halted_cyc`, `ex_ret_ops`, `ex_no_retire.load_not_complete`, and `ex_no_retire.not_complete`.

## Integration Points

These events are foundational for Zen 4 performance metrics. They integrate with `pipeline.json` for top-down style dispatch-slot analysis and with recommended metrics for macro-op retirement and other core execution summaries.

## Risks

Events with similar names can count cycles, instructions, ops, or microcode operations, and substituting one for another changes metric meaning. The `ex_no_retire.*` subevents are used in pipeline formulas, so mask correctness is important for backend-memory versus backend-CPU attribution.

## Test/Build Signals

Signals include valid JSON, successful pmu-events generation, `perf list` exposing Zen 4 core names, and runtime validation where cycle, retired op, divider, interrupt, and no-retire counters move under targeted workloads.
