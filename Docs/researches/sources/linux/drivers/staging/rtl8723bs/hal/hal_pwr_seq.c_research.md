# Research: sources/linux/drivers/staging/rtl8723bs/hal/hal_pwr_seq.c

## Purpose
Provides RTL8723B power transition tables as `struct wlan_pwr_cfg` arrays for on/off, card disable/enable, suspend/resume, hardware power-down, and low-power-state transitions.

## Important APIs/Data Structures
The file defines data arrays only: `rtl8723B_power_on_flow`, `rtl8723B_radio_off_flow`, `rtl8723B_card_disable_flow`, `rtl8723B_card_enable_flow`, `rtl8723B_suspend_flow`, `rtl8723B_resume_flow`, `rtl8723B_hwpdn_flow`, `rtl8723B_enter_lps_flow`, `rtl8723B_leave_lps_flow`, `rtl8723B_enter_swlps_flow`, and `rtl8723B_leave_swlps_flow`. Each is composed from transition macros such as `RTL8723B_TRANS_CARDEMU_TO_ACT` and `RTL8723B_TRANS_END`.

## Control Flow
There is no executable control flow in this file. Power-sequence consumers iterate the arrays and execute each encoded register action until the transition-end marker is reached.

## Dependencies
Includes `hal_pwr_seq.h`, which supplies `struct wlan_pwr_cfg`, step counts, and transition macro expansions.

## Integration Points
The arrays are consumed by RTL8723BS power control and hardware init/deinit code outside this source file. They encode the firmware/hardware contract for card emulation, active mode, suspend, power-down, and LPS state transitions.

## Risks
Array sizes are manually tied to macro-provided step counts; mismatched macro definitions can cause build errors or malformed sequences. Transition correctness depends entirely on generated macro content not visible in this file.

## Test/Build Signals
Compile-time array sizing is the main build signal. Runtime validation should cover power-on, card-disable, suspend/resume, and LPS enter/leave paths on SDIO hardware.
