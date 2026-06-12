# Research: sources/linux/drivers/misc/ibmasm/heartbeat.c

## Purpose
Handles service-processor heartbeats sent to the OS and integrates panic handling so the service processor can reboot a panicked OS instead of receiving false heartbeat replies.

## Important APIs/Data Structures
Public functions are `ibmasm_register_panic_notifier()`, `ibmasm_unregister_panic_notifier()`, `ibmasm_heartbeat_init()`, `ibmasm_heartbeat_exit()`, and `ibmasm_receive_heartbeat()`. It uses the `sp->heartbeat` reusable `struct command` and a static `suspend_heartbeats` flag.

## Control Flow
Initialization allocates a heartbeat command buffer. Incoming heartbeat messages are ignored if heartbeats are suspended; otherwise the received dot command is copied into the reusable command buffer, its type is changed to `sp_write`, and it is executed as the response. A panic notifier sets `suspend_heartbeats`, and heartbeat exit waits for any response, sets suspension, and drops the heartbeat command.

## Dependencies
Depends on Linux panic notifier APIs, command execution from `command.c`, dot-command header definitions, and service-processor state from `ibmasm.h`.

## Integration Points
`dot_command.c` routes `sp_heartbeat` messages here. `module.c` initializes heartbeats during probe, registers/unregisters the panic notifier at module load/unload, and exits heartbeat handling during removal.

## Risks
`suspend_heartbeats` is global, so one device panic/removal affects all service processors. The heartbeat command object is reused and must not be freed while an execution is pending. During panic, stopping replies intentionally changes system-management behavior.

## Test/Build Signals
Runtime signals include successful OS-up causing periodic heartbeat interrupts, heartbeat replies preventing service-processor reboot during normal operation, and no replies after panic notifier or removal sets suspension.
