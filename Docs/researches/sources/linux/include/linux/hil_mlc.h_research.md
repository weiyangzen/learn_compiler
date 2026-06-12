# Research: sources/linux/include/linux/hil_mlc.h

## Purpose
This header defines the HP-HIL Master Link Controller state-machine interface and shared controller state used by backend drivers such as HP SDC MLC.

## Important APIs/Data Structures
Important definitions include `enum hilse_act`, `hilse_func`, `struct hilse_node`, backend callback types `hil_mlc_cts/out/in`, `struct hil_mlc_devinfo`, `struct hil_mlc_serio_map`, and the main `struct hil_mlc`. Public APIs are `hil_mlc_register` and `hil_mlc_unregister`.

## Control Flow
The MLC progresses through state-engine nodes that output packets, check clear-to-send, wait for input, expect specific packets, or call functions. Success, error, and timeout paths branch via `good`, `bad`, and `ugly` node indexes.

## Dependencies
It includes HIL protocol definitions, time, interrupts, semaphores, serio, and list infrastructure.

## Integration Points
Backend hardware drivers provide CTS/out/in operations and tasklet scheduling. The MLC maps discovered HIL devices to serio ports for input subsystem consumers.

## Risks
State-machine indexes, semaphores, tasklet context, and input packet queues must remain synchronized. Device map arrays have fixed sizes, so discovery and stale device tracking need bounds care.

## Test/Build Signals
Build HP-HIL MLC users. Runtime tests should cover registration, auto-configuration, device attach/detach, timeout/error branches, and serio event delivery.
