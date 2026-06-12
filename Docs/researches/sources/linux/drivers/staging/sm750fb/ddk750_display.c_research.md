# Research: sources/linux/drivers/staging/sm750fb/ddk750_display.c

## Purpose
`ddk750_display.c` implements logical display output routing for SM750 hardware. It selects panel/CRT controller paths, enables or disables primary/secondary timing and planes, runs panel power sequencing, controls DAC power, and applies CRT DPMS state.

## Important APIs/Data Structures
- `set_display_control()` is the internal helper for enabling/disabling timing and plane bits on panel or CRT display control registers.
- `primary_wait_vertical_sync()` waits for a configured number of primary-panel vertical sync transitions.
- `sw_panel_power_sequence()` toggles panel FPEN, DATA, and VBIASEN bits with vertical-sync waits.
- `ddk750_set_logical_disp_out()` is the public routing function taking an `enum disp_output` bitfield from `ddk750_display.h`.

## Control Flow
`ddk750_set_logical_disp_out()` decodes usage bits embedded in the `enum disp_output` value. If panel path selection is requested, it updates `PANEL_DISPLAY_CTRL_SELECT`; if CRT path selection is requested, it updates `CRT_DISPLAY_CTRL_SELECT` and clears blanking. It then enables/disables primary and secondary timing/plane state through `set_display_control()`, optionally runs the panel sequence, calls the DAC macro when requested, and applies DPMS when requested.

`set_display_control()` enables timing before plane on display enable, then repeatedly writes until the non-reserved register bits match the requested value. On disable, it clears plane then timing. Vertical sync waiting is skipped if the panel PLL or panel timing is off, preventing infinite waits.

## Dependencies
The file depends on register definitions from `ddk750_reg.h`, MMIO helpers from `ddk750_chip.h`, output bitfield definitions from `ddk750_display.h`, and power helpers/macros from `ddk750_power.h`.

## Integration Points
Higher-level display setup code uses `ddk750_set_logical_disp_out()` after mode timing has been programmed by `ddk750_mode.c`. DAC and DPMS handling integrates with `ddk750_power.c`. The output enum in `ddk750_display.h` provides precomposed LCD/CRT primary/secondary routing requests.

## Risks
- The enable loop in `set_display_control()` has no explicit maximum iteration count for plane enable, so persistent register mismatch could spin indefinitely.
- `sw_panel_power_sequence()` only ORs bits when enabling and does not explicitly clear them for disable-style values.
- The primary vertical sync wait polls MMIO in tight loops and assumes hardware status changes.
- Output bitfields combine values and usage masks; malformed combinations can program multiple unrelated controls.

## Test/Build Signals
- Build coverage should catch register macro drift between display and power headers.
- Hardware tests should verify LCD1/LCD2/CRT routing for primary and secondary controllers.
- Display enable/disable tests should observe timing and plane bits and ensure no hangs when PLL/timing are off.
- DPMS and DAC tests should confirm monitor power state changes through the combined output enum values.
