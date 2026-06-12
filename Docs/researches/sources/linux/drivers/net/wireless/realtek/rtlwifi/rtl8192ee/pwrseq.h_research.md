# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/pwrseq.h

## Purpose
`pwrseq.h` defines the RTL8192E hardware power-state transition scripts. It describes the chip's power states and encodes register write, polling, and delay commands for transitions among card emulation, active mode, suspend, card-disabled, power-down, and low-power state.

## Important APIs/Data Structures
- Power-state documentation names POFF, PDN, CARDEMU, ACT, LPS, and SUS states.
- Step count macros define expected lengths for transition arrays.
- Transition macros such as `RTL8192E_TRANS_CARDEMU_TO_ACT`, `RTL8192E_TRANS_ACT_TO_CARDEMU`, `RTL8192E_TRANS_CARDEMU_TO_SUS`, `RTL8192E_TRANS_ACT_TO_LPS`, and `RTL8192E_TRANS_LPS_TO_ACT` expand to `struct wlan_pwr_cfg` initializers.
- Extern declarations expose the arrays defined in `pwrseq.c`.
- Alias macros such as `RTL8192E_NIC_PWR_ON_FLOW`, `RTL8192E_NIC_DISABLE_FLOW`, and `RTL8192E_NIC_LPS_ENTER_FLOW` provide driver-facing names.

## Control Flow
The file is declarative. Each transition macro expands into a sequence of power commands with fields for offset, cut mask, fabrication mask, interface mask, base address, command type, mask, and value. The parser later executes writes, polling loops, and delays until it reaches `PWR_CMD_END`.

## Dependencies
- Includes `../pwrseqcmd.h` for `struct wlan_pwr_cfg`, command identifiers, interface masks, base-address constants, and delay values.
- Used by `pwrseq.c` to instantiate arrays and by `hw.c` through flow alias macros.

## Integration Points
- Provides the exact hardware scripts consumed by `_rtl92ee_init_mac()` and `_rtl92ee_poweroff_adapter()`.
- Encodes PCIe, USB, and SDIO interface masks, though this RTL8192EE PCIe driver mainly uses `PWR_INTF_PCI_MSK`.
- Low-power firmware paths depend on the ACT-to-LPS and LPS-to-ACT scripts for DMA pause, TX pause, TSF clock switching, MAC/BB reset, and interrupt cleanup.

## Risks
- Register offsets and bit meanings are encoded as magic values; a wrong mask or ordering can prevent the chip from powering up or down.
- Step-count macros must remain synchronized with macro command counts and extern array sizes.
- Some macros cover non-PCIe interfaces; edits for this PCIe driver could accidentally break shared RTL8192E transition definitions.
- The comments preserve vendor-document assumptions; they are important context because the command data itself is not self-validating.

## Test/Build Signals
- Build checks macro syntax and array declarations when `pwrseq.c` is compiled.
- Runtime validation comes from `rtl_hal_pwrseqcmdparsing()` success or failure in hardware initialization and shutdown paths.
