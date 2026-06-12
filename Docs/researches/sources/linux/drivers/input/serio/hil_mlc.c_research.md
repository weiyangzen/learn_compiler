# Research: sources/linux/drivers/input/serio/hil_mlc.c

## Purpose
`hil_mlc.c` implements the generic HP-HIL multi-loop controller state machine and exposes discovered HIL devices as Linux `serio` ports. It is transport-independent: lower drivers provide `in`, `out`, and `cts` callbacks and an ISR path, while this file handles loop discovery, polling, device identity caching, and HIL-to-serio byte delivery.

## Important APIs/data structures
The exported APIs are `hil_mlc_register()` and `hil_mlc_unregister()`. The central object is `struct hil_mlc` from `<linux/hil_mlc.h>`, including callbacks, semaphores, packet buffers, discovered-device maps, and allocated `struct serio` ports. The static `hil_mlc_se[]` array of `struct hilse_node` encodes the HIL state engine. `hil_mlc_serio_map` binds a visible serio port back to an MLC and discovered-device slot.

## Control flow
Module init starts a global timer and enables a disabled tasklet. `hil_mlc_register()` initializes an MLC instance, allocates `HIL_MLC_DEVMEM` serio ports, registers them, links the MLC into the global list, and schedules the state tasklet. `hil_mlcs_process()` walks all registered MLCs and repeatedly calls `hilse_donode()` until a node requests a break. Nodes send HIL packets, wait for expected packets/timeouts, capture ID/RSC/EXD/RNM data, match devices, and enter operate/repoll mode. Poll responses are split by device address and emitted through each port driver’s interrupt callback.

## Dependencies
This file depends on HIL protocol definitions in `<linux/hil_mlc.h>` and `<linux/hil.h>`, the serio core, semaphores, timers, tasklets, list locking, and lower transport drivers. It does not perform hardware I/O itself.

## Integration points
`hp_sdc_mlc.c` is the visible transport in this work item. HIL client drivers bind to the created `SERIO_HIL_MLC`/`SERIO_HIL` ports. The lower driver schedules `mlc->tasklet` and releases `mlc->isem` when input is complete.

## Risks
The state engine is table-driven and timing-sensitive; incorrect node transitions can leave the loop in reset, discovery, or polling forever. The file uses global tasklet/timer state shared by all MLCs. Serio close forcefully clears `serio->drv`, and comments note unfinished wakeup behavior. Emulated info-command responses in `hil_mlc_serio_write()` only support selected HIL commands.

## Test/build signals
Build coverage requires `CONFIG_HIL_MLC`-style configuration and a transport provider. Runtime signals include successful module load, registered `HIL_SERIO*` ports, HIL device rescans, periodic polling, and absence of timeout/stuck warnings.
