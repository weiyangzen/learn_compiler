# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.c

## Purpose
`pwrseq.c` materializes RTL8723B WLAN power transition flows as arrays of `struct wlan_pwr_cfg`. The arrays are parsed by common rtlwifi power-sequence code to move the NIC among card emulation, active, radio-off, card-disable, suspend, hardware power-down, and low-power states.

## Important APIs/data structures
- `rtl8723B_power_on_flow` transitions card-emulation to active.
- `rtl8723B_radio_off_flow` transitions active to card-emulation.
- `rtl8723B_card_disable_flow` transitions active/card-emulation to card disabled.
- `rtl8723B_card_enable_flow` transitions card disabled to card-emulation to active.
- `rtl8723B_suspend_flow` and `rtl8723B_resume_flow` cover suspend/resume transitions.
- `rtl8723B_hwpdn_flow` handles hardware power-down.
- `rtl8723B_enter_lps_flow` and `rtl8723B_leave_lps_flow` describe firmware low-power-state transitions.

## Control flow
There is no function control flow in this file. Each array concatenates transition macros from `pwrseq.h` and terminates with `RTL8723B_TRANS_END`. Runtime power sequencing occurs when callers pass these arrays to `rtl_hal_pwrseqcmdparsing`.

## Dependencies
The file depends on `../pwrseqcmd.h` for `struct wlan_pwr_cfg` and parser command definitions, and on local `pwrseq.h` for transition macros and step-count constants.

## Integration points
`hw.c` reaches these arrays through macros such as `RTL8723_NIC_ENABLE_FLOW`, `RTL8723_NIC_DISABLE_FLOW`, and `RTL8723_NIC_LPS_ENTER_FLOW` from `pwrseq.h`. The common power-sequence parser consumes the arrays during MAC init, card disable, and LPS transitions.

## Risks
Array dimensions must match the number of transition macro entries plus the end marker; mismatches can truncate or overrun parser input. The `card_disable_flow` and `card_enable_flow` dimensions include `RTL8723B_TRANS_CARDEMU_TO_PDN_STEPS` but the disable array uses `RTL8723B_TRANS_CARDEMU_TO_CARDDIS`, so correctness depends on those macro step counts being compatible. Because these are raw hardware sequences, order changes can leave power rails, clocks, or firmware state inconsistent.

## Test/build signals
Compilation checks array sizing and macro availability. Runtime validation is visible through successful NIC enable/disable, suspend/resume, LPS enter/leave, and absence of init failures from `rtl_hal_pwrseqcmdparsing`.
