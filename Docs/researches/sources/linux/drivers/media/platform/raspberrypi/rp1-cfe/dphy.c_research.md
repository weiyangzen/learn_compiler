# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/dphy.c

## Purpose
This file implements low-level control for the DesignWare CSI-2 DPHY host used by the RP1 CFE driver. It programs lane count, reset/shutdown state, and high-speed frequency range before CSI-2 reception starts.

## Important APIs/data structures
The public APIs are `dphy_probe()`, `dphy_start()`, and `dphy_stop()`. Static helpers read/write DPHY host registers and perform test-interface transactions. `dphy_set_hsfreqrange()` maps a requested Mbps rate to the DPHY databook HSFREQRANGE code table. `struct dphy_data` is declared in `dphy.h` and supplies base address, device, lane counts, and link rate.

## Control flow
`dphy_probe()` reads the version register and logs the decoded major/minor version. `dphy_start()` writes active lane count, runs `dphy_init()`, releases reset, and waits briefly. `dphy_init()` asserts reset/shutdown, toggles the test clear/clock interface, writes the HSFREQRANGE transaction, then deasserts shutdown and PHY reset. `dphy_stop()` forces one lane active and asserts reset.

## Dependencies
The file depends on MMIO accessors, microsecond sleeps, device logging, and the local `dphy.h` definition. It is called by `csi2.c` rather than registering its own platform device.

## Integration points
`csi2_open_rx()` calls `dphy_start()` after `cfe.c` has computed active lanes and DPHY Mbps from the remote source link frequency. `csi2_close_rx()` calls `dphy_stop()` during stream teardown.

## Risks
The HSFREQRANGE table and test-interface transaction sequence must match the PHY databook. Out-of-range rates only log an error and still select a table entry, so caller validation matters. Active lane counts are written as `active_lanes - 1`, so zero lanes would underflow if not handled before start.

## Test/build signals
Build signals are successful linkage into `rp1-cfe`. Runtime signals include DPHY version logs, start logs showing expected Mbps and lane count, successful CSI-2 frame reception after `dphy_start()`, and clean stop/reset during streamoff.
