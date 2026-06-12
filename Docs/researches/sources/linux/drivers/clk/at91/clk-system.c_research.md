# Research: sources/linux/drivers/clk/at91/clk-system.c

## Purpose
This file implements AT91 system clocks, which are named PMC-controlled outputs such as `uhpck`, `udpck`, and `pck0/1/...` enabled through the system clock enable/disable registers.

## Important APIs/Data Structures
- `struct clk_system` stores the regmap, system-clock ID, and a suspend snapshot.
- `is_pck()` identifies PCK-style system clocks that require readiness polling after enable.
- `clk_system_prepare()`, `clk_system_unprepare()`, and `clk_system_is_prepared()` are the key lifecycle operations.
- `at91_clk_register_system()` is the constructor used by SoC setup files and legacy OF compatibility glue.

## Control Flow
- Prepare writes the ID bit to `AT91_PMC_SCER`. If the ID is in the PCK range 8-15, it then busy-waits until the same bit appears in `AT91_PMC_SR`.
- Unprepare writes the ID bit to `AT91_PMC_SCDR`.
- `is_prepared()` first checks `AT91_PMC_SCSR`; PCK clocks then also require the corresponding status bit in `AT91_PMC_SR`.
- Save/restore tracks enable state and re-prepares the clock after resume when needed.
- Registration validates the ID and parent information, then exposes a one-parent clock with `CLK_SET_RATE_PARENT` plus caller-supplied flags.

## Dependencies
- Linux common clock framework and AT91 PMC system-clock register definitions.
- `at91_clk_pms` state from `pmc.h`.
- SoC setup files that supply names, parents, and flags for each system clock ID.

## Integration Points
- System clocks are the consumer-visible wrappers around many SoC-level outputs such as USB host/device clocks and programmable-clock outputs.
- `pck*` system clocks are the main bridge from programmable clocks to actual device-consumable outputs.
- Save/restore integrates into the PMC-wide suspend path in `pmc.c`.

## Risks
- The ID namespace is sparse and shared with status bits; a wrong ID enables or polls the wrong system clock.
- PCK readiness is polled with a busy loop and no explicit timeout, so broken hardware state can stall callers.
- Parent correctness is entirely supplied by SoC setup tables; this file does not validate whether the declared parent makes semantic sense for the ID.

## Test/Build Signals
- Build signal: successful compile against PMC system-clock register macros and `SYSTEM_MAX_ID`.
- Runtime signal: prepare/unprepare should flip `SCER/SCDR` bits, and PCK clocks should also expose readiness via `SR`.
- Suspend/resume signal: enabled system clocks should be re-prepared on restore.
- Failure signal: invalid IDs or missing parent data reject registration with `-EINVAL`.
