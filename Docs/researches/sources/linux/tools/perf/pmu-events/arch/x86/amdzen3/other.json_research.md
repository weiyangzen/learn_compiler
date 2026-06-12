# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/other.json

## Purpose

This file defines miscellaneous Zen 3 frontend and dispatch PMU events for perf. The events focus on dispatch queue emptiness, decoder-sourced ops, integer and FP dispatch classification, and dispatch token stalls caused by frontend, scheduler, register-file, branch, AGU, or retire-token resources.

## Important APIs/Data Structures

The file is a JSON array of event descriptors using `EventName`, `EventCode`, `UMask`, and `BriefDescription`. Event families include `de_dis_uop_queue_empty_di0`, `de_dis_cops_from_decoder.*`, `de_dis_dispatch_token_stalls1.*`, and `de_dis_dispatch_token_stalls2.*`.

## Control Flow

Perf treats the file as declarative input. The pmu-events tooling parses each descriptor and emits aliases for the Zen 3 core PMU. At runtime, perf maps a selected alias to the event code and mask and collects the matching frontend or dispatch stall count.

## Dependencies

The descriptors depend on Zen 3 dispatch/frontend PMU encodings and perf's JSON event schema. Recommended metrics can reference decoder and dispatch events to calculate op-cache or macro-op dispatch behavior.

## Integration Points

These events integrate with the broader Zen 3 PMU table as supplemental frontend and dispatch diagnostics. They help connect low-level decoder and dispatch-resource stalls with core retirement and cache metrics from sibling JSON files.

## Risks

The file groups several dispatch-token stall causes under similar event names and shared event codes. A mask error would reclassify the stall source. The names are implementation-specific and should not be generalized to all x86 or all AMD generations without checking the generation-specific files.

## Test/Build Signals

Signals include JSON parse success, generated pmu-events output, `perf list` exposing the `de_dis_*` events, and runtime counts that vary under decoder-heavy, FP-heavy, branch-heavy, and scheduler-pressure workloads on Zen 3.
