# Research: sources/linux/drivers/cpuidle/cpuidle-at91.c

## Purpose
This is a small AT91 cpuidle driver that exposes architectural WFI and a deeper RAM self-refresh standby state provided by platform-specific standby code.

## Important APIs/Data Structures
- `at91_standby` is a function pointer supplied via `platform_data`.
- `at91_idle_driver` defines two states: `ARM_CPUIDLE_WFI_STATE` and `RAM_SR`.
- `at91_enter_idle()` invokes the standby callback for the deeper state.

## Control Flow
- Probe stores the standby callback from `pdev->dev.platform_data` and registers the static cpuidle driver.
- When the governor selects state 1, `at91_enter_idle()` runs the platform standby function and returns the chosen state index.

## Dependencies
- Generic cpuidle framework.
- ARM cpuidle helpers for the WFI state macro.
- A board/platform layer that passes the standby entrypoint through `platform_data`.

## Integration Points
- Built when `CONFIG_ARM_AT91_CPUIDLE` is enabled.
- Uses a builtin platform driver and expects another AT91 platform component to instantiate it with the proper callback.

## Risks
- The file has no local validation of the supplied standby callback.
- It relies on legacy `platform_data`, so portability to pure-DT systems depends on external glue.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-at91.o`.
- Runtime success means probe receives valid platform data and cpuidle registers two states.
- Deeper-state validation should confirm actual DDR self-refresh entry/exit rather than just WFI fallback.
