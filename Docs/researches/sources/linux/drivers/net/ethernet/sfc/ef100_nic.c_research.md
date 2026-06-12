# Research: sources/linux/drivers/net/ethernet/sfc/ef100_nic.c

## Purpose
`ef100_nic.c` implements the EF100 NIC backend: MCDI transport, datapath capability discovery, event and interrupt processing, PHY/filter/stat/reset handling, design-parameter validation, MAE/representor PF setup, NIC probe/remove, and the EF100 PF/VF `struct efx_nic_type` operation tables.

## Important APIs and Data Structures
- `struct ef100_nic_data` is defined in `ef100_nic.h` and stores MCDI DMA buffer, datapath caps, warm boot count, event queue phase bits, stats, m-port information, MAE privilege, and TSO design limits.
- MCDI callbacks `ef100_mcdi_request()`, `ef100_mcdi_poll_response()`, `ef100_mcdi_read_response()`, and `ef100_mcdi_poll_reboot()` implement the EF100 firmware command path.
- `efx_ef100_init_datapath_caps()` reads capability flags, VI stride, MAC stat count, and enables TSO/GSO feature bits when supported.
- `ef100_ev_process()` drains EF100 event queues using phase bits and dispatches RX, TX completion, MCDI, and driver events.
- `ef100_check_design_params()` parses TLV hardware design parameters and validates queue granularity, TSO limits, and compatibility flags.
- `ef100_probe_main()`, `ef100_probe_vf()`, `ef100_probe_netdev_pf()`, and `ef100_remove()` are the NIC lifecycle APIs.
- `ef100_pf_nic_type` and `ef100_vf_nic_type` publish the PF/VF operation tables.

## Control Flow
NIC probe allocates EF100 private data, installs default design-parameter values, reads and validates design parameters from MMIO TLVs, allocates the MCDI DMA buffer, reads the warm boot count with retries, cancels stale firmware commands via doorbell write, initializes MCDI, resets the function, enables event logging, records PF index and port number, reads firmware version and privilege mask, rejects old event descriptor firmware, and rejects firmware using unsolicited-event credits unsupported by this driver.

Netdev probe later calls capability and PHY helpers from this file. PF-specific netdev setup initializes TC state when SR-IOV and MAE privilege are available, looks up base/uplink m-ports, initializes MAE, enumerates representor m-ports, and enables hardware TC features if TC initialization succeeds.

Event processing uses an event-queue phase bit per channel. While events match the current phase and budget remains, RX events go to `efx_ef100_ev_rx()`, TX completions to `ef100_ev_tx()`, MCDI events to common MCDI handling, and driver/debug events to logging. Read pointer wrap toggles the stored phase bit.

Reset handling closes the netdevice. TX watchdog reset reattaches and reopens without MCDI reset; `RESET_TYPE_ALL` performs an MCDI reset then reopens; other reset types leave the device closed.

## Dependencies
This file includes EF100 register definitions and TX/RX headers, shared SFC common/channel/MCDI/filter/port/selftest infrastructure, and optional SR-IOV/TC/MAE support. Within the listed files, it depends on constants from `ef100_regs.h`, private data declarations from `ef100_nic.h`, netdev probe helpers from `ef100_netdev.h`, and representor initialization/finalization from `ef100_rep.c`.

## Integration Points
`ef100.c` selects `ef100_pf_nic_type` or `ef100_vf_nic_type` during PCI probe and calls the `.probe` method defined here. `ef100_netdev.c` calls `efx_ef100_init_datapath_caps()`, `ef100_phy_probe()`, `ef100_filter_table_probe()`, `ef100_get_mac_address()`, and `ef100_probe_netdev_pf()`. The NIC type tables route common SFC operations for RX/TX/event/filter/MCDI/stats/reset/PHY to EF100-specific or shared implementations.

## Risks
- Design-parameter parsing is a gatekeeper for hardware compatibility; accepting unsupported TLVs could make queue sizing or TSO unsafe, while rejecting too aggressively can block valid hardware.
- Firmware version parsing uses a four-component string comparison; unexpected firmware version formats compare as equal rather than newer/older.
- MCDI reboot detection returns `-EIO` on warm boot count changes but `ef100_mcdi_reboot_detected()` is empty, unlike EF10; resource recovery depends on higher-level reset behavior.
- Event queue phase tracking must stay synchronized with hardware wrap behavior; lost phase changes can stall event processing.
- PF MAE/representor initialization logs warnings but does not fail probe, so a netdevice may come up without hardware TC or representor functionality.

## Test and Build Signals
Build should cover PF and VF NIC type tables, SR-IOV/MAE-enabled and disabled builds, and all referenced TX/RX/filter callbacks. Runtime signals include successful design-parameter validation, MCDI reset/logging, capability discovery, TSO limit propagation, PHY configuration, event queue processing, interrupt self-test, stats updates, filter table up/down with default VLANs, PF MAE/TC setup, clean reset reopen, and clean `ef100_remove()` freeing MCDI and MAE/representor state.
