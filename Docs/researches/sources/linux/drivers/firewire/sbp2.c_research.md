# Research: sources/linux/drivers/firewire/sbp2.c

## Purpose

This file implements the FireWire SBP-2 storage driver, presenting IEEE 1394 storage targets as SCSI devices. It discovers SBP-2 logical units from FireWire unit directories, logs in or reconnects across bus generations, submits SCSI commands as SBP-2 ORBs, handles status writes from the target, and applies known bridge workarounds.

## Important APIs/Data Structures

- `struct sbp2_target` represents one IEEE 1212 unit directory and embeds the per-target FireWire state, SCSI host data, management agent address, GUID, workaround flags, max payload, and block/unblock counters.
- `struct sbp2_logical_unit` represents one SBP-2 LUN with a status FIFO address handler, command block agent address, login id, delayed work state, ORB list, and generation tracking.
- `struct sbp2_orb`, `struct sbp2_management_orb`, and `struct sbp2_command_orb` model the base ORB lifecycle, management requests, and SCSI command requests.
- `sbp2_send_management_orb()`, `sbp2_send_orb()`, `sbp2_status_write()`, and `complete_command_orb()` are the main protocol execution helpers.
- `scsi_driver_template` binds the file to the SCSI midlayer through `queuecommand`, `sdev_init`, `sdev_configure`, and abort handling.
- Module parameters `exclusive_login` and `workarounds` influence login behavior and device quirk handling.

## Control Flow

- `sbp2_init()` registers `sbp2_driver` on the FireWire bus; matching uses the SBP-2 unit specifier and software version entries.
- `sbp2_probe()` rejects local nodes, allocates a `Scsi_Host`, enables physical DMA, scans the unit directory, initializes workaround and payload limits, and queues login work for each discovered logical unit.
- `sbp2_login()` sends an SBP-2 login management ORB, updates target node/generation state, resets the command block agent, optionally delays inquiry, and creates the SCSI device. On a bus reset race it logs out and retries.
- `sbp2_update()` runs after FireWire topology changes: it reenables physical DMA, conditionally blocks SCSI I/O for stale LUs, resets retry counts, and queues reconnect/login work.
- `sbp2_reconnect()` attempts `SBP2_RECONNECT_REQUEST`, falling back to login after repeated or same-generation failures, then cancels stale ORBs and unblocks I/O.
- `sbp2_scsi_queuecommand()` builds a command ORB, maps scatter-gather data either directly or via an SBP-2 page table, DMA-maps the request, and writes the ORB pointer to the command block agent.
- `sbp2_remove()` unblocks the host, cancels work, removes SCSI devices, logs out active LUs, unregisters status handlers, and releases the SCSI host.

## Dependencies

- FireWire core APIs provide device matching, CSR parsing, address handlers, transactions, bus generation/node IDs, physical DMA enabling, and workqueue access.
- SCSI midlayer APIs provide host allocation, device creation/removal, command queueing, scatterlist DMA mapping, sense data reporting, and error handling.
- DMA mapping, krefs, completions, spinlocks, delayed work, module parameters, and endian helpers support ORB lifetime and wire-format conversion.
- The file relies on FireWire constants and CSR keys for SBP-2 unit directory parsing and command register addressing.

## Integration Points

- Integrates upward with the SCSI subsystem by creating `Scsi_Host` and `scsi_device` instances and exposing the `ieee1394_id` sysfs attribute.
- Integrates downward with FireWire hardware through asynchronous write transactions, high-memory address handlers for target status FIFO writes, and CSR register writes such as `CSR_BUSY_TIMEOUT`.
- Device quirk integration occurs through a built-in firmware/model table plus the `workarounds` module parameter.
- Bus reset integration depends on FireWire generation tracking and SCSI request blocking/unblocking to force midlayer retry during reconnect windows.

## Risks

- ORB lifetime is race-prone because a status write can arrive before the transaction completion callback; the kref and `rcode` protocol must remain consistent.
- Generation and node-id ordering is protected by memory barriers. Removing or moving these barriers could send ORBs to stale nodes after bus resets.
- Management ORB timeouts, retry loops, and cancellation paths are sensitive to lost status writes and partially completed DMA mappings.
- The target block/unblock counters span all LUs on a target; incorrect updates could leave SCSI I/O permanently blocked or allow I/O before reconnect.
- Device workaround flags alter inquiry, capacity, mode sense, power condition, and transfer limits; incorrect matching can break otherwise compliant devices.

## Test/Build Signals

- Build signals include successful compilation of the FireWire SBP-2 module with SCSI and FireWire headers and registration of `sbp2_driver`.
- Runtime probe signals are device notices for login/reconnect, target release, workaround selection, and failed management ORBs.
- SCSI behavior can be checked through successful device enumeration, `ieee1394_id` sysfs output, command completion, and SCSI error handling after forced bus resets.
- Regression-sensitive paths include DMA mapping failures, multi-entry scatterlists, status sense conversion, reconnect fallback, and timeout-driven ORB cancellation.
