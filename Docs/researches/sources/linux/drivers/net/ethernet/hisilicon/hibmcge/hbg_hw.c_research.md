# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.c

## Purpose
Provides HIBMCGE hardware register programming for device spec discovery, event notification, IRQ mask/status/clear handling, MAC address/filter/pause/MTU/link settings, descriptor submission, RX buffer filling, FIFO thresholds, and base hardware initialization.

## Important APIs/Data Structures
Important functions include `hbg_hw_event_notify`, `hbg_hw_init`, `hbg_hw_get_irq_status`, `hbg_hw_irq_clear`, `hbg_hw_irq_is_enabled`, `hbg_hw_irq_enable`, `hbg_hw_set_uc_addr`, `hbg_hw_set_mtu`, `hbg_hw_mac_enable`, `hbg_hw_get_fifo_used_num`, `hbg_hw_set_tx_desc`, `hbg_hw_fill_buffer`, `hbg_hw_adjust_link`, `hbg_hw_set_mac_filter_enable`, `hbg_hw_set_pause_enable`, `hbg_hw_get_pause_enable`, and `hbg_hw_set_rx_pause_mac_addr`.

## Control Flow
Initialization waits for valid hardware specs, reads device limits and MAC/PHY properties, configures endian mode, RX parsing/buffer sizing, transmit control, and FIFO thresholds. Event notification serializes with `HBG_NIC_STATE_EVENT_HANDLING`, writes an event request, and polls for spec-valid/request-clear. Link adjustment disables MAC, writes speed/duplex, performs a core reset event, re-enables MAC, and optionally schedules NP link repair if MAC link does not come up.

## Dependencies
Depends on `hbg_reg.h` addresses/masks, register helper macros from `hbg_hw.h`, Linux polling helpers, VLAN/Ethernet constants, and `hbg_np_link_fail_task_schedule`.

## Integration Points
Called by probe/rebuild/reset, MDIO link adjustment, main netdev open/stop, IRQ handling, TX/RX data path, ethtool, debugfs, and MAC filter management.

## Risks
Register bit semantics are hardware-specific; wrong masks can break interrupt routing or data movement. `hbg_hw_event_notify` is a shared serialized path, so stuck firmware can block init/reset/link changes. MTU-specific burst-length tuning implies hardware drops above 2000 unless configured carefully.

## Test/Build Signals
Signals include successful probe spec read, valid MAC address, working interrupt enable/clear behavior, link speed changes, ethtool register dump values, and no event timeout logs.
