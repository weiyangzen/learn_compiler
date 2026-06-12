# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.h

## Purpose
`icssm_prueth_switch.h` declares the switch-mode API used across the ICSSM core and switchdev files. It is the local interface for STP state access, FDB lifecycle and mutation, switch queue geometry, host/port firmware configuration, and dual-PRU switch firmware boot/shutdown.

## Important APIs/Data Structures
- Declares `icssm_prueth_sw_set_stp_state()` and `icssm_prueth_sw_get_stp_state()`.
- Declares exported `sw_queue_infos[][4]` for switch TX/RX queue selection from the core data path.
- Declares FDB table lifecycle functions and FDB add/delete/learn/purge functions.
- Declares switch firmware memory setup functions `icssm_prueth_sw_hostconfig()` and `icssm_prueth_sw_emac_config()`.
- Declares `icssm_prueth_sw_boot_prus()` and `icssm_prueth_sw_shutdown_prus()`.

## Control Flow
The header has no implementation, but its functions are sequenced by `icssm_prueth.c`: host config during shared initialization, per-port config and FDB init during open, boot after config, shutdown during stop, and FDB free when no EMACs remain configured. Switchdev uses the STP and FDB entry points from notifier callbacks and deferred work.

## Dependencies
Includes Linux switchdev plus local `icssm_prueth.h`, `icssm_prueth_fdb_tbl.h`, and `icssm_switchdev.h`. The include chain makes it sensitive to `struct prueth`, `struct prueth_emac`, and `struct switchdev_notifier_fdb_info` definitions.

## Integration Points
This is the main compile-time link between the core driver, switch implementation, and switchdev notifier implementation. Firmware integration is represented indirectly through queue-info and FDB functions implemented in `icssm_prueth_switch.c`.

## Risks
Because this header exposes switch internals to the core, changes to function semantics must be coordinated across open/stop and notifier paths. `sw_queue_infos` is declared as a two-dimensional array with four queues per port; any queue-count change must update both declaration and definitions. Forward declarations are not used, so include cycles can surface if new headers are added carelessly.

## Test/Build Signals
Successful ICSSM switch build validates declarations against implementations. Runtime test signals are indirect: switch open/close, switch firmware boot, switchdev FDB events, and STP updates must all link and execute through this interface.
