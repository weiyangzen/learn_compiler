# Research: sources/linux/drivers/macintosh/via-pmu-event.c

## Purpose
`via-pmu-event.c` exposes PMU power-button and lid events through the Linux input subsystem on KeyLargo-based PMU systems.

## Important APIs/Data Structures
- `pmu_input_dev` is the input device named `PMU`.
- `via_pmu_event(int key, int down)` maps PMU event IDs to input reports.
- The device advertises `EV_KEY`/`KEY_POWER` and `EV_SW`/`SW_LID`.

## Control Flow
A late initcall allocates and registers the input device only when `pmu_get_model()` reports `PMU_KEYLARGO_BASED`. `via_pmu_event()` ignores calls before registration, switches on event ID, reports the key/switch state, and syncs the input device.

## Dependencies
It depends on input core and PMU model/event constants. Event IDs come from `via-pmu-event.h`, and calls are made by `via-pmu.c` when environment interrupts carry button/lid status.

## Integration Points
This is a companion to `via-pmu.c`; it translates PMU environment interrupt payloads into standard input events. Userland consumes events through normal evdev paths.

## Risks
Only KeyLargo-based PMUs are enabled, with a comment questioning other models. Event payload interpretation is not in this file, so wrong upstream decoding would produce wrong input states. There is no explicit cleanup path for the late-init input device.

## Test/Build Signals
Build requires input and PMU support. Runtime checks include a registered input device named `PMU`, `KEY_POWER` events for PMU power event IDs, and `SW_LID` state changes for lid events.
