# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.c

## Purpose

`polaris_baco.c` implements Polaris and VegaM BACO enter/exit sequences using common BACO command tables, with alternate programming paths for `CHIP_VEGAM`.

## Important APIs/data structures

- `polaris_baco_set_state()` is the exported state-transition entry point.
- Static `baco_cmd_entry` tables cover shared GPIO setup, framebuffer request rejection, clock switching, PLL shutdown, clock request handling, BACO entry, BACO exit, and BIOS scratch cleanup.
- `use_bclk_tbl_vg` and `turn_off_plls_tbl_vg` are VegaM-specific alternatives selected by `hwmgr->chip_id == CHIP_VEGAM`.

## Control flow

The function obtains current state through `smu7_baco_get_state()` and returns success if already at the requested state. Entry always runs GPIO and FB request-rejection tables, then selects normal Polaris or VegaM BCLK/PLL tables, runs clock request handling, and finally runs the BACO entry table. Exit waits 20 ms, runs the exit table, then clears BIOS scratch 6 and 7 through the cleanup table.

## Dependencies

The file depends on Polaris/VegaM-era GMC 8.1, BIF 5.0, DCE 11.0, and SMU 7.1.3 register headers, plus `polaris_baco.h`, `smu7_baco.h`, and `baco_program_registers()` from `common_baco.c`.

## Integration points

Polaris-family hardware managers can expose this function via the generic PowerPlay BACO callbacks used by `amd_powerplay.c`. The VegaM branch allows the same API to service the special VegaM chip path selected in `hwmgr.c`.

## Risks

The function ignores failures from several setup tables and only uses the final entry/exit and cleanup outcomes to return success. Literal register offsets such as `0xda2` and SMC indirect addresses make the sequence sensitive to ASIC revisions. The VegaM branch must stay aligned with `hwmgr->chip_id` selection; using the wrong sequence can misprogram PLL or clock gating state.

## Test/build signals

Build success requires all register headers and common BACO symbols. Runtime signals include correct BACO state reports for Polaris and VegaM, no wait failures during PLL/entry/exit sequences, and successful device operation after BACO exit and scratch cleanup.
