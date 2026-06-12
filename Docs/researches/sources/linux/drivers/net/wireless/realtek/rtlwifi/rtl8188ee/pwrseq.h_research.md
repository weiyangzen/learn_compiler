# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/pwrseq.h

## Purpose
`pwrseq.h` defines the RTL8188EE hardware power-state transition scripts used by `pwrseq.c` and interpreted by the shared rtlwifi power-sequence parser. It documents the chip power states and provides macros for card-emulation to active, active to card-emulation, suspend/resume, card disable/enable, power down, and LPS enter/leave transitions.

## Important APIs and Data Structures
- Step-count macros define expected array lengths for each transition plus end sentinel.
- Transition macros expand to `struct wlan_pwr_cfg` initializers with offset, cut mask, fab mask, interface mask, base address, command, bit mask, and value.
- External arrays declared here are defined in `pwrseq.c`.
- Alias macros such as `RTL8188EE_NIC_PWR_ON_FLOW`, `RTL8188EE_NIC_DISABLE_FLOW`, and `RTL8188EE_NIC_LPS_ENTER_FLOW` expose the arrays to hardware code.

## Control Flow
- This header encodes data rather than C functions. The actual control flow occurs when `rtl_hal_pwrseqcmdparsing()` walks an aliased array and executes each command until `RTL8188EE_TRANS_END`.
- Primitive transitions are combined in `pwrseq.c` to form higher-level flows such as card disable and resume.

## Dependencies
- Includes `../pwrseqcmd.h` for power command constants, masks, base-address identifiers, delay encodings, and `struct wlan_pwr_cfg`.
- Register offsets and masks are hardware-specific to the RTL8188EE power architecture.

## Integration Points
- `hw.c` uses these flow aliases during `_rtl88ee_init_mac()` and `_rtl88ee_poweroff_adapter()`.
- The shared rtlwifi power-sequence command parser supplies the execution engine and filters entries by cut/fab/interface masks.

## Risks
- Header guard name references RTL8723E, not RTL8188EE, which is misleading.
- Several transitions include USB/SDIO entries even though this driver file is PCIe-oriented; correct interface masks are essential.
- The card-enable extern size uses the same step-count expression as card-disable even though the macro composition is card-disable-to-card-emulation plus card-emulation-to-active; the current constants match numerically, but the expression can mislead maintainers.
- Hardware scripts are hard to unit test; errors usually appear as power-on/off hangs or inaccessible registers.

## Test/Build Signals
- Compile-time checks ensure macro expansion fits declared array sizes.
- Runtime signals include successful MAC init, clean poweroff, LPS transitions, and suspend/resume behavior without polling timeouts in the power-sequence parser.
