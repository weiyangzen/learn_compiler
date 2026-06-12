# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.h

## Purpose
`pwrseq.h` defines the RTL8723A power-state transition recipes used by RTL8723AE PCIe hardware. It describes state names, step counts, command tuples, exported flow declarations, and driver-facing aliases.

## Important APIs and Data Structures
- Step-count macros size transition arrays for CARDEMU-to-ACT, ACT-to-CARDEMU, suspend/resume, power-down, card enable/disable, LPS enter/leave, and end markers.
- Transition macros expand to `struct wlan_pwr_cfg` entries in `{ offset, cut_msk, fab_msk/interface_msk, base/cmd, msk, value }` form.
- Extern declarations expose all arrays defined in `pwrseq.c`.
- Aliases such as `RTL8723_NIC_ENABLE_FLOW`, `RTL8723_NIC_DISABLE_FLOW`, and `RTL8723_NIC_LPS_ENTER_FLOW` give `hw.c` chip-neutral names.

## Control Flow
The header encodes declarative control flow for the power parser. Commands include writes, polling waits, and delays to disable software LPS, wait for power readiness, release WLON reset, suspend/resume interfaces, stop PCIe DMA, pause TX, reset MAC/BB, and restart WMAC TRX.

## Dependencies
- Includes `../pwrseqcmd.h` for `PWR_*` masks, command IDs, base addresses, and `struct wlan_pwr_cfg`.
- Expanded by `pwrseq.c`, then interpreted by `rtl_hal_pwrseqcmdparsing()` in hardware paths.

## Integration Points
- Directly included by `hw.c` and `pwrseq.c`.
- Supplies the flows passed to `rtl_hal_pwrseqcmdparsing()` during MAC init, LPS enter, and card disable.

## Risks
- The comments mention six hardware states and transition names; macro edits must preserve the hardware document's ordering constraints.
- PCIe, USB, and SDIO masks coexist in the same transition macros; wrong masks can make a PCIe flow execute irrelevant commands or miss required ones.
- Step-count constants must stay synchronized with macro entry counts and array declarations.

## Test and Build Signals
- Build checks macro syntax and array sizes through `pwrseq.c`.
- Runtime validation requires power on/off, suspend/resume, and LPS transitions on actual RTL8723AE hardware.
