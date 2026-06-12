# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/frontend.json

## Purpose

This file defines three Westmere-EP SP frontend decode events. The events count decoded macro instructions, macro-fused decoded instructions, and decoded two-uop instructions.

## Important APIs/Data Structures

The JSON array contains `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`. Each object uses `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`.

## Control Flow

There is no executable control flow. Consumers read the three objects and expose them as named event aliases for the raw frontend PMU encodings.

## Dependencies

The events depend on Westmere-EP SP frontend PMU support and generic counters `0,1,2,3`. No entry requires PEBS, MSR filters, counter masks, edge detection, or inversion.

## Integration Points

These names integrate with perf frontend analysis on the SP model. They provide decode-count signals that pair with pipeline stall and instruction queue events in the SP pipeline file.

## Risks

Because the file is small and simple, the main risk is accidental omission from model mapping or generated output. Schema-only tests are not enough; the three exact event names should be checked.

## Test/Build Signals

Signals include JSON parse success, exactly three events, and sample period `2000000` on all entries. Perf event generation should show the three decode events for Westmere-EP SP without special handling.
