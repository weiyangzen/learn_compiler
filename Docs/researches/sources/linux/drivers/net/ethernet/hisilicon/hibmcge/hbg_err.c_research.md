# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.c

## Purpose
Implements HIBMCGE reset/rebuild logic and PCI error recovery callbacks.

## Important APIs/Data Structures
Exports `hbg_rebuild`, `hbg_reset`, `hbg_err_reset`, and `hbg_set_pci_err_handler`. Uses `enum hbg_reset_type`, NIC state bits, `struct pci_error_handlers`, MAC filter state, user pause settings, MTU, and hardware event notifications.

## Control Flow
Rebuild reinitializes hardware then restores MAC filters, MTU, pause configuration, and pause MAC address. Reset prepare serializes on `HBG_NIC_STATE_RESETTING`, rejects function resets while the netdev is running, detaches the device, records reset type, and asks hardware for reset. Reset done validates type, rebuilds, reattaches the netdev, and clears state. `hbg_err_reset` closes/reopens the netdev under RTNL around a function reset. PCI error callbacks request reset, re-enable PCI where needed, and invoke reset preparation/done paths.

## Dependencies
Depends on rtnetlink, PCI error recovery, PHY/netdevice lifecycle helpers, `hbg_hw_event_notify`, and hardware restore helpers from `hbg_hw`.

## Integration Points
Scheduled by IRQ error handling and service work, called by ethtool reset, used by stop-path rebuild after hardware TX/RX clear, and installed into the PCI driver during module init.

## Risks
Reset is refused while the port is up unless `hbg_err_reset` first closes it; callers must choose the right path. State-bit cleanup on failures is critical to avoid a permanently resetting or reset-failed device. User settings restoration assumes filter slot 0 remains the host MAC.

## Test/Build Signals
Signals include successful ethtool dedicated reset, PCI AER recovery callback registration, clean close/reopen after error interrupts, and incrementing `reset_fail_cnt` only on actual rebuild/event failures.
