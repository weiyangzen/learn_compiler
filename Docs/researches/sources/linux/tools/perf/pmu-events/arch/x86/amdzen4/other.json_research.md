# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/other.json

## Purpose

This file defines miscellaneous Zen 4 frontend, dispatch, and restart PMU events for perf. It includes resync or non-cacheable redirects, op queue emptiness, source of dispatched ops, decoder dispatch classes, dispatch token stalls, and no-dispatch-per-slot causes.

## Important APIs/Data Structures

The file is a JSON array of core PMU descriptors with `EventName`, `EventCode`, `UMask`, and `BriefDescription`. Major families include `resyncs_or_nc_redirects`, `de_op_queue_empty`, `de_src_op_disp.*`, `de_dis_ops_from_decoder.*`, `de_dis_dispatch_token_stalls1.*`, `de_dis_dispatch_token_stalls2.*`, and `de_no_dispatch_per_slot.*`.

## Control Flow

The JSON is declarative input for perf's pmu-events generator. Generated aliases let perf program the Zen 4 core PMU for selected frontend and dispatch events during profiling.

## Dependencies

The descriptors depend on Zen 4 frontend and dispatch PMU encodings. `pipeline.json` depends on events from this file, especially `de_no_dispatch_per_slot.no_ops_from_frontend`, `de_no_dispatch_per_slot.backend_stalls`, `de_no_dispatch_per_slot.smt_contention`, `de_src_op_disp.all`, and `resyncs_or_nc_redirects`.

## Integration Points

This file is a key input for Zen 4 pipeline metrics. It connects raw dispatch-slot loss and op-source counters to higher-level frontend bound, backend bound, SMT contention, bad speculation, and restart classifications.

## Risks

The same event family can represent stall causes, op sources, or slot losses, so formulas must use the correct semantic class. `resyncs_or_nc_redirects` combines restart-like causes, and consumers should avoid presenting it as only branch misprediction or only non-cacheable redirect behavior.

## Test/Build Signals

Signals include valid JSON, successful pmu-events generation, `perf list` visibility, and pipeline metrics evaluating successfully because their referenced `de_*` and restart events resolve.
