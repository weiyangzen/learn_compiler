# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.c

## Purpose

`ci_baco.c` implements the CI/Bonaire-era BACO enter and exit sequence using static register-command tables interpreted by `common_baco.c`.

## Important APIs/data structures

- `ci_baco_set_state()` is the exported entry point for changing CI ASIC BACO state.
- Static `struct baco_cmd_entry` arrays describe GPIO isolation, framebuffer request rejection, BCLK/SPLL/MPLL switching, PLL shutdown, BACO entry, BACO exit, and cleanup.
- `BACO_CNTL__PWRGOOD_MASK` combines power-good bit masks used during BACO exit validation.

## Control flow

`ci_baco_set_state()` first asks `smu7_baco_get_state()` for the current state and exits early if it already matches the target. For `BACO_STATE_IN`, it sequentially programs GPIO, FB request rejection, BCLK usage, PLL shutdown, and BACO entry tables; success of the final entry table returns zero. For `BACO_STATE_OUT`, it waits at least 20 ms, runs the exit table, then clears selected BIOS scratch and CP microcode address registers through the cleanup table.

## Dependencies

The file depends on CI-era register headers for GMC 7.1, BIF 4.1, DCE 8.0, SMU 7.0.1, and GFX 7.2. It includes `ci_baco.h`, which brings in `smu7_baco.h`, and relies on `baco_program_registers()` from `common_baco.c`.

## Integration points

The CI SMU7 hardware-manager backend can expose this function through its BACO callback. The common interpreter performs the actual MMIO writes, read-modify-writes, waits, and delays on the `pp_hwmgr` device.

## Risks

The sequence uses many literal register values and indirect SMC-index writes; a wrong table order can leave clocks, PLLs, GPIO pads, or BACO isolation in an unsafe state. `baco_program_registers()` returns `bool`, but intermediate setup table failures are not checked before proceeding to the final entry table. Exit success depends on power-good and RCU/BIF wait conditions matching the hardware.

## Test/build signals

Build coverage requires all CI register definitions and BACO symbols to compile. Runtime signals include `get_state` reporting transitions into and out of BACO, no wait timeouts in the common interpreter, successful resume after BACO exit, and stable scratch/firmware state after cleanup.
