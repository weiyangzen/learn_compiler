# Research: sources/linux/drivers/macintosh/via-pmu-event.h

## Purpose
`via-pmu-event.h` defines the small private event interface between the PMU transport and the PMU input-event companion driver.

## Important APIs/Data Structures
- `PMU_EVT_POWER` identifies power-button events.
- `PMU_EVT_LID` identifies lid switch events.
- `via_pmu_event(int key, int down)` is declared for use by `via-pmu.c`.

## Control Flow
The header has no runtime control flow. It provides constants and a function prototype guarded by `__VIA_PMU_EVENT_H`.

## Dependencies
It has no include dependencies. The implementation depends on input/PMU headers in `via-pmu-event.c`.

## Integration Points
The PMU interrupt handler calls `via_pmu_event()` with these IDs when it decodes environment interrupts. The companion C file maps them to Linux input key/switch codes.

## Risks
The event namespace is private and minimal; adding new PMU event types requires synchronizing both the header and implementation. Callers must pass boolean-like `down` values with semantics appropriate for the mapped input code.

## Test/Build Signals
Build signal is successful inclusion by `via-pmu.c` and `via-pmu-event.c`. Runtime signal is correct propagation of power/lid PMU events to input when event support is configured.
