# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr_vbios_smu.h

## Purpose

This header declares Renoir VBIOS SMU helper functions used by the DCN21 clock manager.

## Important APIs/Data Structures

- Clock APIs include SMU version, DISPCLK, DPPCLK, hard-min DCFCLK, min deep-sleep DCFCLK, and PHYCLK setters.
- Power APIs include DCN low-power state, 48 MHz TMDS/DP reference powerdown, PME workaround, and periodic retraining disabled query.
- `enum dcn_pwr_state` is forward declared for low-power state calls.

## Control Flow

The header has no runtime flow. It lets `rn_clk_mgr.c` call the mailbox operations implemented in `rn_clk_mgr_vbios_smu.c`.

## Dependencies

Includers must provide `struct clk_mgr_internal`, `bool`, and `enum dcn_pwr_state`. The implementation depends on Renoir MP mailbox registers and DC logging/timeout helpers.

## Integration Points

This is the narrow interface between RN clock-management policy and the firmware mailbox. It centralizes all DCN21 SMU message access needed by the listed clock manager file.

## Risks

The API mixes return-value semantics: some setters return actual kHz while others are `void`, so callers must know which requests can be validated. The include-guard closing comment references DCN10 RV1, a harmless but confusing copy-forward artifact.

## Test/Build Signals

Build signal is successful compilation of `rn_clk_mgr.c` against all declarations and linkage with the implementation. Runtime signal is clean Renoir clock/power mailbox traffic without timeout or assertion paths.
