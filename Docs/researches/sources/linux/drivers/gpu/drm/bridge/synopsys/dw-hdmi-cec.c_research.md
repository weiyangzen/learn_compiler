# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c

## Purpose
`dw-hdmi-cec.c` implements the classic DesignWare HDMI CEC platform driver. It exposes a Linux CEC adapter backed by parent DW-HDMI register access callbacks and handles CEC transmit, receive, IRQ, notifier, and suspend/resume state.

## Important APIs/Data Structures
- `struct dw_hdmi_cec_data` from `dw-hdmi-cec.h` supplies parent HDMI pointer, register ops, and IRQ.
- `struct dw_hdmi_cec` stores parent ops, logical-address bitmap, `cec_adapter`, RX message buffer, TX/RX completion flags, notifier, IRQ, and saved interrupt registers for PM.
- `dw_hdmi_cec_ops` implements CEC adapter enable, log-address, and transmit operations.
- Register enum values define CEC control/status, TX/RX data, address, mask, polarity, mute, and lock registers.

## Control Flow
Probe validates platform data, allocates state, initializes the hardware into a masked/disabled state, allocates a CEC adapter with connector-info capability, installs cleanup, requests a shared threaded IRQ, registers a CEC notifier against the parent device, and registers the adapter. Enabling CEC clears control/status, unlocks RX, resets logical addresses, calls parent `enable`, and unmasks relevant interrupts. Disabling masks interrupts, clears polarity, and calls parent `disable`. Transmit writes the message bytes, length, and a control value derived from signal-free-time, then starts transmission. The hard IRQ acknowledges CEC status, converts TX status bits to Linux CEC status values, copies RX bytes on EOM, unlocks hardware, and wakes the thread. The thread reports transmit completion and received messages to the CEC core.

## Dependencies
The driver depends on Linux platform, IRQ, slab, scheduler barrier, and module APIs; media CEC and CEC notifier APIs; and the parent DW-HDMI CEC ops for register access and clock/power enablement.

## Integration Points
The driver binds as platform device `dw-hdmi-cec` with platform data from the parent DW-HDMI core. It registers a userspace CEC character device through the CEC framework and associates it with the HDMI hardware using `cec_notifier_cec_adap_register`.

## Risks
Correct operation depends on parent read/write/enable/disable ops and a valid IRQ. RX/TX flags cross hardirq and threaded contexts; memory barriers are used around RX completion but changes here need care. The logical-address bitmap keeps broadcast bit 15 set with each valid logical address. Probe cleanup differs before and after `cec_register_adapter`, so adapter lifecycle rules must be preserved. Suspend/resume only saves/restores CEC interrupt/address registers, not every possible hardware state.

## Test/Build Signals
Build signals require `CONFIG_DRM_DW_HDMI_CEC`, CEC core, and notifier support. Runtime signals include adapter registration, logical address programming, CEC transmit status for OK/NACK/arbitration/error, receive EOM handling, notifier association, and suspend/resume retaining logical address and interrupt mask state.
