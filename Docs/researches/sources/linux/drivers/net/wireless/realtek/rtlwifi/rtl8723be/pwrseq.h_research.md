# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.h

## Purpose
This header defines RTL8723B hardware power-state transition scripts for the rtl8723be PCI driver. The macros expand to `struct wlan_pwr_cfg` entries consumed by the common rtlwifi power-sequence executor, covering power-on, radio-off, card disable/enable, suspend/resume, hardware power-down, and low-power-state entry/exit flows.

## Important APIs/Data Structures
- Includes `../pwrseqcmd.h`, which supplies `struct wlan_pwr_cfg`, command constants such as `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_CMD_DELAY`, and interface/cut/fab masks.
- Step-count macros such as `RTL8723B_TRANS_CARDEMU_TO_ACT_STEPS` size the exported flow arrays.
- Transition macros such as `RTL8723B_TRANS_ACT_TO_LPS` are ordered register operations with fields for offset, cut mask, fab mask, interface mask, base address, command, bit mask, and value.
- Extern flow declarations expose `rtl8723B_power_on_flow`, `rtl8723B_radio_off_flow`, `rtl8723B_card_disable_flow`, and related arrays.
- `RTL8723_NIC_*_FLOW` aliases bind the generic NIC flow names to the RTL8723B-specific arrays.

## Control Flow
The file is declarative. Runtime control enters through the rtlwifi power-sequence interpreter, which walks one of the externally defined arrays until the `RTL8723B_TRANS_END` marker. Each transition sequence programs MAC, SDIO, USB, or PCIe-local registers, sometimes polling for hardware state before continuing. The ACT-to-LPS flow pauses DMA and TX, waits for transmit queues to drain, gates/reset BB/MAC blocks, and leaves scheduler state sane. The LPS-to-ACT flow wakes via RPWM, restores clocks, reenables WMAC TRX and BB, and clears TX pause.

## Dependencies
- Depends on `BIT()` and the power-sequence command model from rtlwifi headers.
- Register offsets are encoded directly rather than through `reg.h` names.
- Interface masks distinguish PCI, USB, and SDIO behaviors even though rtl8723be is the PCIe driver; shared RTL8723B sequences include all bus variants.

## Integration Points
- Hardware initialization, suspend/resume, card disable, and RF power-state operations select the `RTL8723_NIC_*_FLOW` aliases.
- The actual arrays are defined outside this header, normally by a companion power-sequence source that concatenates these macros.
- Correct flow lengths must match the number of entries in each transition macro plus the end marker.

## Risks
- The transition macros use literal offsets and bit masks, so mistakes are hard to catch with type checking.
- Any mismatch between step-count macros and actual macro entries can truncate or overrun flow arrays.
- Polling entries can hang or time out if hardware state differs from the expected RTL8723B power architecture.
- Shared USB/SDIO/PCIe entries make it easy to apply an operation to the wrong interface mask.

## Test/Build Signals
- Build signal: this header must compile with the files that define the extern arrays and include `pwrseqcmd.h`.
- Runtime signal: successful NIC power-on, radio-off, suspend/resume, and LPS transitions without power-sequence timeout messages.
- Regression signal: failures would likely appear as firmware download failures, PCIe DMA not restarting, stuck TX pause, or inability to wake from LPS/suspend.
