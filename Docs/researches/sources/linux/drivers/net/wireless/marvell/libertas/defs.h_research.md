# Research: sources/linux/drivers/net/wireless/marvell/libertas/defs.h

## Purpose
This header defines Libertas-wide constants and debug macros. It provides driver name defaults, debug bit masks and logging wrappers, buffer sizes, multicast/channel limits, wake-on-LAN criteria, mesh constants, interrupt bits, power and retry defaults, TX flags, and firmware revision helpers used across the driver.

## Important APIs/Data Structures
Important exported state is `extern unsigned int lbs_debug`. Debug APIs are macros such as `lbs_deb_main`, `lbs_deb_net`, `lbs_deb_mesh`, `lbs_deb_scan`, `lbs_deb_assoc`, `lbs_deb_cmd`, `lbs_deb_rx`, `lbs_deb_tx`, and `lbs_deb_hex`, all controlled by `CONFIG_LIBERTAS_DEBUG`/`DEBUG`.

Important constants include `LBS_NUM_CMD_BUFFERS`, `LBS_CMD_BUFFER_SIZE`, `LBS_UPLD_SIZE`, `MRVDRV_MAX_MULTICAST_LIST_SIZE`, channel and association limits, host-sleep wake criteria, WOL rule values, interrupt status bits, mesh capability values, TX mesh flag aliases, power-save states, connection states, firmware revision macros, and packet type identifiers.

## Control Flow
The only executable-style control is in debug macros. When debugging is enabled, a debug bitmask controls whether messages or hex dumps are printed; otherwise the macros compile to no-ops. All other content is constant data used by other control paths.

## Dependencies
The header includes spinlock definitions and depends on kernel logging APIs when debug is enabled. Its constants are consumed by command, cfg80211, debugfs, TX/RX, mesh, and bus code.

## Integration Points
`dev.h` includes this header for private-state constants. `cmd.c`, `cmdresp.c`, `cfg.c`, `debugfs.c`, and transport files use its debug groups, buffer sizes, power states, and wake criteria to share one firmware vocabulary.

## Risks
Constants here are firmware ABI values. Changing command buffer sizes, upload size, power states, WOL masks, or mesh flags can break transport, command, or firmware interaction. Debug macros compile away when disabled, so code must not rely on debug expressions for side effects.

## Test/Build Signals
Build with `CONFIG_LIBERTAS_DEBUG=y` and disabled to verify macro coverage. Runtime signals include useful debug filtering by `lbs_debug`, successful command allocation using `LBS_NUM_CMD_BUFFERS` and `LBS_CMD_BUFFER_SIZE`, and correct WOL/power-save behavior using the defined bit masks.
