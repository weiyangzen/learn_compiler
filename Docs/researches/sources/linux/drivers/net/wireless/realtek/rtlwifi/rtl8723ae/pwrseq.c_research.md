# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.c

## Purpose
`pwrseq.c` materializes RTL8723A/RTL8723E power-transition command arrays from macros in `pwrseq.h`. These arrays are consumed by the rtlwifi power-sequence parser to move the NIC among card emulation, active, low-power, suspend, power-down, and disabled states.

## Important APIs and Data Structures
- Exports `struct wlan_pwr_cfg` arrays: `rtl8723A_power_on_flow`, `rtl8723A_radio_off_flow`, `rtl8723A_card_disable_flow`, `rtl8723A_card_enable_flow`, `rtl8723A_suspend_flow`, `rtl8723A_resume_flow`, `rtl8723A_hwpdn_flow`, `rtl8723A_enter_lps_flow`, and `rtl8723A_leave_lps_flow`.
- Array sizes are compile-time sums of transition step counts plus `RTL8723A_TRANS_END_STEPS`.
- The data structure `struct wlan_pwr_cfg` comes from `../pwrseqcmd.h`.

## Control Flow
This file has no functions. Each exported array concatenates one or more transition macros and terminates with `RTL8723A_TRANS_END`. Runtime control flow occurs when `rtl_hal_pwrseqcmdparsing()` iterates these arrays in `hw.c` and shared power-sequence code.

## Dependencies
- Includes `../pwrseqcmd.h` for command structure and command/base/interface masks.
- Includes `pwrseq.h` for transition macros, array length constants, extern declarations, and aliases.

## Integration Points
- `hw.c` uses `RTL8723_NIC_ENABLE_FLOW`, `RTL8723_NIC_LPS_ENTER_FLOW`, and `RTL8723_NIC_DISABLE_FLOW` aliases when initializing and powering down the adapter.
- Shared rtlwifi power parser interprets the command arrays.

## Risks
- Array length constants must match the number of macro-expanded entries; mismatch can create compile-time initializer issues or runtime parser overrun risk.
- Flows include interface-specific commands even though this driver is PCIe; shared macros cover USB/SDIO too, so mask correctness matters.
- Any edit to transition order can break low-level power state handshakes.

## Test and Build Signals
- Compile validates array sizes and macro expansion syntax.
- Runtime signals include successful NIC enable, card disable, suspend/resume, hardware power-down, and LPS enter/leave without power-sequence parser failures.
