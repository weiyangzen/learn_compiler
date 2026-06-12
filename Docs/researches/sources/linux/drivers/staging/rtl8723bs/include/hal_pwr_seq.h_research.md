# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_pwr_seq.h

## Purpose
Defines RTL8723B hardware power-state transition sequences as arrays of power-sequence command initializers. The sequences describe transitions among power off, power down, card emulation, active, low-power, and suspend states.

## Important APIs/Data Structures
Important macros include step counts such as `RTL8723B_TRANS_CARDEMU_TO_ACT_STEPS`, `RTL8723B_TRANS_ACT_TO_CARDEMU_STEPS`, `RTL8723B_TRANS_ACT_TO_LPS_STEPS`, and transition bodies such as `RTL8723B_TRANS_CARDEMU_TO_ACT`, `RTL8723B_TRANS_ACT_TO_CARDEMU`, `RTL8723B_TRANS_CARDEMU_TO_SUS`, `RTL8723B_TRANS_LPS_TO_ACT`, and `RTL8723B_TRANS_END`. Each row encodes offset, cut/fab/interface masks, base address, command type, mask, and value.

## Control Flow
The power executor includes this header, selects a transition macro based on desired state change, then walks the command rows. Commands write register bits, poll for readiness, or delay for a specified time. The comments identify important operations such as enabling MAC LDO, releasing isolation, polling power-ready bits, toggling WLON reset, and configuring GPIO wake interrupts.

## Dependencies
Includes `HalPwrSeqCmd.h` for command structure and constants such as `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_BASEADDR_MAC`, and interface masks. Uses `BIT*` macros from shared service definitions.

## Integration Points
Used by RTL8723B HAL power-up/down, suspend/resume, IPS, LPS, and possibly WoWLAN paths. It connects `rtw_pwrctrl.h` policy to concrete MAC register transitions.

## Risks
This is hardware sequencing data: order, delay, mask, and interface conditions are all critical. Some commands are interface-specific while this driver is SDIO, so mask handling must be correct. A wrong step count can cause executors to overrun or stop early.

## Test/Build Signals
Build must instantiate these macro rows into the expected command arrays. Runtime signals are reliable card activation, suspend/resume, IPS/LPS entry and exit, and absence of polling timeouts in power transitions.
