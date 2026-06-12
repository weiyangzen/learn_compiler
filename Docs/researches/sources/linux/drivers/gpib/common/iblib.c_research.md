# Research: sources/linux/drivers/gpib/common/iblib.c

## Purpose
This file implements common GPIB bus operations above the hardware driver callbacks. It provides controller transitions, command/read/write sequencing, online/offline lifecycle, autospolling, status calculation, waits, line queries, address configuration, EOS, service request handling, and interface clear/remote enable helpers.

## Important APIs/Data Structures
Important functions are `ibcac`, `ibcmd`, `ibgts`, `ibonl`, `iboffline`, `iblines`, `ibrd`, `ibrpp`, `ibppc`, `ibrsv2`, `ibsic`, `ibrsc`, `ibsre`, `ibpad`, `ibsad`, `ibeos`, `ibstatus`, `general_ibstatus`, `ibwait`, and `ibwrt`. It uses `struct gpib_board`, `struct gpib_interface`, `struct gpib_status_queue`, `struct gpib_descriptor`, and a local `struct wait_info` for timed waits.

## Control Flow
Command operations call `ibcac` to assert ATN and become controller active, optionally check for command acceptors through line status, then call the hardware `command` callback under the board timeout. Reads and writes move a controller board to standby with `ibgts`, arm a timeout, and call the hardware `read` or `write` callback until the requested data or END condition is reached. `ibonl` allocates the common board buffer, calls the selected driver's attach method, starts the autospoll kthread when supported, and marks the board online. `iboffline` stops autospoll, detaches the driver, deallocates common buffers/events, and clears online state.

Autospoll waits for SRQ status, confirms the board is master and has active autospollers, pins the provider module, and calls `autopoll_all_devices`. `ibwait` either returns immediate status or temporarily releases `big_gpib_mutex`, starts a wait timer, sleeps on the board wait queue until a requested status bit appears, then reacquires the mutex and applies clear/set masks.

## Dependencies
This file depends on `ibsys.h`, Linux delays, kthreads, vmalloc, wait queues, timers from `gpib_os.c`, and hardware callbacks supplied by the selected `gpib_interface`. It calls common functions such as `gpib_allocate_board`, `gpib_deallocate_board`, `autopoll_all_devices`, `num_status_bytes`, and `num_gpib_events`.

## Integration Points
The ioctl layer in `gpib_os.c` is the main caller. Board-specific drivers provide the callback table used for actual bus line manipulation, data transfer, addressing, polling, and status updates. The autospoll thread bridges interrupt-derived SRQ state to serial polling of open devices.

## Risks
The file contains duplicated `gpib_deallocate_board(board)` in `iboffline` and an unconditional-looking duplicated `status |= EVENT` line in `general_ibstatus`, both worth review. Timeout accounting is noted as imperfect because ioctl loops can restart per-chunk timers. Autospoll marks SRQ as stuck when polling returns no positive result, which may suppress later autopolling until state is reset by opening devices.

## Test/Build Signals
Useful tests cover online/offline transitions, reads/writes with timeout and END handling, command writes with no listeners, `ibwait` immediate and blocking paths, autospoll on SRQ, service request behavior in controller/non-controller modes, and status bit consistency for CMPL, EVENT, RQS, SRQI, CIC, ATN, LACS, and TACS.
