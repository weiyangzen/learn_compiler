# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/frontend.json

## Purpose

This file defines a small Westmere-EX frontend PMU event category. It contains three aliases for decoded macro instructions, macro-fused decoded instructions, and decoded two-uop instructions.

## Important APIs/Data Structures

The file is a JSON array of three pmu-events records:

- `MACRO_INSTS.DECODED`: event code `0xD0`, mask `0x1`, instructions decoded.
- `MACRO_INSTS.FUSIONS_DECODED`: event code `0xA6`, mask `0x1`, macro-fused instructions decoded.
- `TWO_UOP_INSTS_DECODED`: event code `0x19`, mask `0x1`, two-uop instructions decoded.

All records use `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, `UMask`, and `BriefDescription`.

## Control Flow

There is no executable control flow. The records are read by the perf pmu-events tooling and become aliases in the generated event map for this CPU model.

## Dependencies

The file depends on the pmu-events JSON schema and Westmere-EX frontend event definitions. It also depends on `counter.json` for the meaning of allowed programmable counters `0,1,2,3`.

## Integration Points

These aliases integrate with perf's event selection and generated PMU tables. They complement broader frontend and pipeline diagnostics in `pipeline.json`, especially branch decode, instruction queue, and uop decode/retirement events.

## Risks

Because this file is small, risks are concentrated in naming and categorization. Moving these aliases or changing names can break scripts that use perf event aliases. The decoded-instruction semantics are close to several pipeline events, so documentation should remain precise enough to avoid confusing macro-instruction counts with uop counts.

## Test/Build Signals

Validation signals include JSON parse success, pmu-events generation, and lookup of all three aliases in generated perf event tables. A simple schema check should ensure all three entries keep the expected `SampleAfterValue` and generic counter availability.
