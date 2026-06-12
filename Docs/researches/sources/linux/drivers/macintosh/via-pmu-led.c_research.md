# Research: sources/linux/drivers/macintosh/via-pmu-led.c

## Purpose
`via-pmu-led.c` registers the front PMU-controlled LED as a Linux LED class device on supported KeyLargo-based Apple laptops and selected PowerMac G5 systems.

## Important APIs/Data Structures
- `pmu_led` is the LED class device named `pmu-led::front`.
- `pmu_blink_req` is a reusable asynchronous PMU request.
- `requested_change` coalesces pending LED on/off requests while a previous PMU request is active.
- `pmu_req_done()` sends the latest deferred change when the prior request completes.

## Control Flow
Late init checks PMU model and root OF `model` string, initializes the lock/request, and registers the LED class device. Brightness changes accept only `LED_OFF` and `LED_FULL`, record the latest requested state, and issue PMU command `0xee 4 0 state` if the current request is complete and the PMU is not system-suspended. Completion replays one deferred state and clears the pending flag.

## Dependencies
It depends on LED class core, PMU APIs, OF model detection, and `pmu_sys_suspended` exported from the PMU driver under suspend configurations.

## Integration Points
The LED appears in the standard LED subsystem and can optionally default to the disk-activity trigger. Hardware access is entirely through PMU requests from `via-pmu.c`.

## Risks
Only binary brightness is supported; intermediate brightness values are ignored. Request coalescing intentionally drops intermediate states, which is acceptable for LED state but can surprise tests expecting every write to generate a PMU command. Model string filtering is conservative.

## Test/Build Signals
Build requires LED and PMU support. Runtime validation includes the `pmu-led::front` LED class entry, on/off writes causing front LED state changes, disk trigger behavior when configured, and no PMU requests while suspended.
