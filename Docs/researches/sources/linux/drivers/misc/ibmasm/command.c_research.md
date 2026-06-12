# Research: sources/linux/drivers/misc/ibmasm/command.c

## Purpose
Implements queued command execution for IBM ASM service processor dot commands. It serializes commands, sends them through the low-level I2O transport, waits for responses, and manages command lifetimes.

## Important APIs/Data Structures
Public functions are `ibmasm_new_command()`, `ibmasm_free_command()`, `ibmasm_exec_command()`, `ibmasm_wait_for_response()`, and `ibmasm_receive_command_response()`. It operates on `struct command` and `struct service_processor`, especially `current_command`, `command_queue`, and `sp->lock`.

## Control Flow
New commands allocate a bounded buffer, initialize a kref, wait queue, status, and list node. `ibmasm_exec_command()` either makes the command current and sends it immediately or queues it behind the current command. `do_exec_command()` calls `ibmasm_send_i2o_message()` and marks failure on send errors. Responses copy MMIO data into the current command buffer, mark completion, wake waiters, drop the current reference, and start the next queued command.

## Dependencies
Depends on `ibmasm.h` for command structures and kref helpers, `lowlevel.h`/`lowlevel.c` for transport, Linux wait queues, spinlocks, and allocation APIs.

## Integration Points
Used by ibmasmfs command files, driver VPD/OS-state dot commands, heartbeat replies, and reverse heartbeat loops. Interrupt dispatch in `dot_command.c` calls `ibmasm_receive_command_response()`.

## Risks
All command transitions depend on `sp->lock` and kref balance. `ibmasm_wait_for_response()` ignores its return value, so callers detect timeout only through unchanged status. `ibmasm_free_command()` unconditionally `list_del()`s the queue node, relying on initialization or dequeue state being valid.

## Test/Build Signals
Runtime signals include command count debug traces, successful VPD/OS state commands during probe, ibmasmfs command reads returning completed buffers, and queued commands executing sequentially after interrupts.
