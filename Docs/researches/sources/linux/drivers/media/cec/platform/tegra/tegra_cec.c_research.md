# Research: sources/linux/drivers/media/cec/platform/tegra/tegra_cec.c

## Purpose
This file implements the NVIDIA Tegra HDMI CEC platform driver for Tegra114/124/210-compatible controllers. It programs CEC timing registers, handles TX/RX FIFO-style interrupts, supports monitor-all mode, and registers a CEC adapter with connector notification.

## Important APIs/Data Structures
`struct tegra_cec` holds the adapter, device, CEC clock, MMIO base, notifier, IRQ, TX/RX completion flags, TX status, RX byte buffer, and preformatted TX register words. Adapter callbacks are `tegra_cec_adap_enable`, `tegra_cec_adap_log_addr`, `tegra_cec_adap_monitor_all_enable`, and `tegra_cec_adap_transmit`. Register and bit definitions come from `tegra_cec.h`.

## Control Flow
Probe parses the HDMI phandle, claims MMIO, maps registers, enables the `cec` clock, requests a threaded IRQ, allocates/registers the adapter, and registers the notifier. Adapter enable clears state, disables hardware, clears interrupts, programs RX/TX timing and interrupt masks, then enables TX/RX mode. Transmit formats each CEC byte with START/EOM/BCAST/RETRY flags and enables TX register empty interrupts. The IRQ handler fills TX registers, receives bytes until EOM, classifies TX errors and success, and wakes the thread to report CEC framework events.

## Dependencies
It depends on platform/OF probing, Tegra clock support, MMIO resource handling, threaded IRQs, CEC notifier, and the CEC core. It includes the local register definition header.

## Integration Points
It matches `nvidia,tegra114-cec`, `nvidia,tegra124-cec`, and `nvidia,tegra210-cec`. It registers adapter `tegra-cec` with monitor-all and connector-info capabilities.

## Risks
TX underrun is treated as an interrupt-timing issue and forces error recovery. The handler masks TX-empty once all bytes are queued; incorrect mask management could stall TX or cause interrupt storms. Suspend/resume only toggles the clock and relies on adapter enable to restore hardware.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_CEC_TEGRA`. Runtime signals include valid probe resource acquisition, clock enable, TX success/NACK/arbitration/low-drive reporting, RX EOM delivery, monitor-all toggling, and correct behavior after suspend/resume.
