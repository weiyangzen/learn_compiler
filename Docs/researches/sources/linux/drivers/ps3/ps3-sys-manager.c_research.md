# Research: sources/linux/drivers/ps3/ps3-sys-manager.c

## Purpose
This file implements the PS3 System Manager VUART port driver. It exchanges structured messages with the system policy module to receive power/reset/thermal events and to request final poweroff or restart operations.

## Important APIs/Data Structures
`struct ps3_sys_manager_header` defines the 16-byte message header used for all protocol messages. Enums define service IDs, notification attributes, external event IDs, button events, next operations, wake sources, and commands. `user_wake_sources` stores wake-on-LAN policy. Exported functions `ps3_sys_manager_get_wol()` and `ps3_sys_manager_set_wol()` expose wake-on-LAN state. `ps3_sys_manager` is the `struct ps3_vuart_port_driver` registered for `PS3_MATCH_ID_SYSTEM_MANAGER`.

## Control Flow
Probe registers platform poweroff/restart operations, sends an attribute subscription for all events, and arms an asynchronous VUART read for the minimum message length. The VUART work callback handles one message and rearms async reading. Message handling reads a header, validates version/size/payload length, dispatches external events and commands, and clears payload bytes for unsupported messages. Power/reset button events set `ps3_sm_force_power_off` and signal ctrl-alt-del. Final poweroff/restart cancels async reads, sends next-operation messages, requests shutdown, then loops handling messages and pausing until the hypervisor destroys the logical partition.

## Dependencies
The driver depends on PS3 LV1 firmware detection, VUART helpers from `ps3-vuart.c`, system-manager core registration functions, reboot/signal helpers, workqueue callbacks, and LV1 pause calls.

## Integration Points
It communicates through VUART port 2 via the VUART port-driver registration API. `ps3_sys_manager_register_ops()` receives final poweroff/restart callbacks. Wake-on-LAN settings are exported for other PS3 platform code. Users do not interact directly with this file; it bridges hardware/system-manager events into Linux reboot and poweroff behavior.

## Risks
Several protocol error paths use `BUG_ON()` or infinite loops, reflecting platform-firmware assumptions rather than robust recovery. Message sizes are hard-coded to 24 or 32 bytes. Module removal is explicitly unsupported. The final poweroff/restart paths never return and depend on receiving and acknowledging a shutdown command. `ps3_sm_force_power_off` uses a barrier but is still global asynchronous state affected by button events.

## Test/Build Signals
Build output is `ps3-sys-manager` under `CONFIG_PS3_SYS_MANAGER`. Runtime signals include registration only when `FW_FEATURE_PS3_LV1` is present, successful VUART async reads, event logs for power/reset/thermal messages, and correct final shutdown/restart handoff through system-manager ops.
