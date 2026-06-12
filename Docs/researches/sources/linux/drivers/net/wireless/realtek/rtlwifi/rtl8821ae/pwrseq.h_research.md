# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.h

## Purpose

`pwrseq.h` defines declarative power-sequence command fragments for RTL8812 and RTL8821A chips. Each transition macro expands to a list of `struct wlan_pwr_cfg` initializers that write, poll, or delay on MAC/SDIO/USB/PCIe power registers. The header also declares the flow arrays defined in `pwrseq.c` and provides public aliases for NIC power operations.

## Important APIs and Data Structures

- `struct wlan_pwr_cfg` from `../pwrseqcmd.h` is the core command type. Entries have offset, cut mask, fab mask, interface mask, base address, command, mask, and value fields.
- RTL8812 step-count macros include transitions between CARDEMU, ACT, SUS, PDN, LPS, and end states.
- RTL8812 transition macros include `RTL8812_TRANS_CARDEMU_TO_ACT`, `RTL8812_TRANS_ACT_TO_CARDEMU`, `RTL8812_TRANS_CARDEMU_TO_SUS`, `RTL8812_TRANS_SUS_TO_CARDEMU`, `RTL8812_TRANS_CARDEMU_TO_CARDDIS`, `RTL8812_TRANS_CARDDIS_TO_CARDEMU`, `RTL8812_TRANS_CARDEMU_TO_PDN`, `RTL8812_TRANS_PDN_TO_CARDEMU`, `RTL8812_TRANS_ACT_TO_LPS`, `RTL8812_TRANS_LPS_TO_ACT`, and `RTL8812_TRANS_END`.
- RTL8821A has analogous step counts and transition macros, with a longer CARDEMU-to-ACT path that also sets LDO, GPIO9 interrupt/wakeup, DPDT/PAPE/LNA ownership, BT startup, and XTAL trim related registers.
- Extern declarations expose all RTL8812 and RTL8821A flow arrays.
- Public aliases map chip operation names to concrete arrays, for example `RTL8821A_NIC_PWR_ON_FLOW`, `RTL8821A_NIC_DISABLE_FLOW`, `RTL8821A_NIC_LPS_ENTER_FLOW`, and their RTL8812 equivalents.

## Control Flow

The header models hardware power as state transitions. A higher-level caller chooses a flow array, and each flow is composed from one or more transition macros plus a `PWR_CMD_END` sentinel. The executor then filters each command by cut, fabrication, and interface masks, applies the command to the selected base address, and stops at the end entry.

For active entry, CARDEMU-to-ACT sequences disable suspend/power-down controls, poll for power readiness, release reset, and configure interface-specific control. For active exit, ACT-to-CARDEMU turns off RF/MAC state and polls the hardware state machine. Suspend and card-disable paths set GPIO, LDO, SOP, suspend, and wakeup bits depending on interface. LPS enter pauses TX, polls scheduler queues, closes BB/RF or resets MAC TRX, and LPS leave signals RPWM, waits, restores clocks, enables WMAC TRX, and clears TX pause.

## Dependencies

- Includes `../pwrseqcmd.h` for command constants such as `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_CMD_DELAY`, `PWR_CMD_END`, `PWR_BASEADDR_MAC`, `PWR_BASEADDR_SDIO`, `PWRSEQ_DELAY_US`, masks for cuts/fabs/interfaces, and `struct wlan_pwr_cfg`.
- Includes `../btcoexist/halbt_precomp.h`, likely for Bluetooth coexistence power context used by included command definitions or adjacent build units.
- Uses common bit macros such as `BIT0`, `BIT1`, and `BIT(n)` style masks supplied by the rtlwifi/kernel include graph.

## Integration Points

- `pwrseq.c` consumes these macros to instantiate arrays.
- Common power-sequence execution code outside this file interprets the arrays and writes hardware registers.
- The aliases at the bottom are the stable names that chip-specific hardware code can use without knowing the concrete array symbol names.
- The state model complements PHY RF power-state logic by describing full NIC/card/interface power transitions.

## Risks

- Step-count macros are manually maintained and must stay large enough for their initializer fragments. The file sometimes allocates arrays using a related but differently named transition count, so count drift can cause fragile compile-time behavior.
- The recipes include interface-specific commands for USB, SDIO, and PCIe even though this driver path is PCIe-oriented; executor mask handling must be correct or irrelevant commands could be applied.
- Many offsets are raw numeric registers with comments rather than named `reg.h` constants, so edits are difficult to audit.
- Polling commands depend on hardware eventually reaching expected values. Wrong masks or values can hang or time out in the executor.
- Power sequencing interacts with BT coexistence, GPIO wakeup, and suspend state; changes can cause wake failures or coexistence regressions.

## Test/Build Signals

- Build success verifies macro syntax, extern declarations, and array initializers through `pwrseq.c`.
- Runtime validation should test power-on, RF-off, disable/enable, suspend/resume, hardware power down, and LPS enter/leave flows on the relevant chip and interface.
- Useful debug signals are successful polling completion at offsets such as `0x0005`, `0x0006`, `0x0109`, `0x05F8`-`0x05FB`, and no unexpected timeouts in the shared power-sequence executor.
