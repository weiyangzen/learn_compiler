# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/pwrseq.c

## Purpose
`pwrseq.c` instantiates RTL8188EE power-transition arrays from macros in `pwrseq.h`. These arrays are consumed by the shared rtlwifi power-sequence parser to move the NIC among card-emulation, active, suspend, power-down, disabled, and low-power states.

## Important APIs and Data Structures
- Global `struct wlan_pwr_cfg` arrays: `rtl8188ee_power_on_flow`, `rtl8188ee_radio_off_flow`, `rtl8188ee_card_disable_flow`, `rtl8188ee_card_enable_flow`, `rtl8188ee_suspend_flow`, `rtl8188ee_resume_flow`, `rtl8188ee_hwpdn_flow`, `rtl8188ee_enter_lps_flow`, and `rtl8188ee_leave_lps_flow`.
- Each array appends one or more transition macros and ends with `RTL8188EE_TRANS_END`.
- Array sizes combine step-count macros and `RTL8188EE_TRANS_END_STEPS`.

## Control Flow
- There is no function control flow. Control is data-driven: `rtl_hal_pwrseqcmdparsing()` iterates these arrays and executes write, polling, delay, and end commands.
- Compound flows concatenate primitive transitions, for example card disable uses active-to-card-emulation plus card-emulation-to-card-disable.

## Dependencies
- Includes `../pwrseqcmd.h` for `struct wlan_pwr_cfg` and command encodings.
- Includes `pwrseq.h` for transition macros, array sizes, and exported symbol declarations.

## Integration Points
- `hw.c` passes `RTL8188EE_NIC_ENABLE_FLOW`, `RTL8188EE_NIC_LPS_ENTER_FLOW`, and `RTL8188EE_NIC_DISABLE_FLOW` into `rtl_hal_pwrseqcmdparsing()` during MAC init and poweroff.
- Other rtlwifi power-management paths can use the RF off, suspend/resume, power-down, and LPS leave arrays through aliases from `pwrseq.h`.

## Risks
- These arrays are pure hardware scripts; incorrect ordering or array size mismatches can leave the NIC in a partially powered state.
- Comments use legacy `/*3 ... */` formatting and one alias comment references RTL8723, which can confuse provenance.
- PCIe-specific behavior is embedded in macros with interface masks; using the wrong interface mask in a flow would skip required commands.

## Test/Build Signals
- Build verifies array sizes and external declarations match.
- Runtime validation is power lifecycle: cold power-on, card disable/enable, LPS enter/leave, suspend/resume, and firmware/PHY accessibility after each transition.
