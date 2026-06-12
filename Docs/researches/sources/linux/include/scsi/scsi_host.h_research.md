# Research: sources/linux/include/scsi/scsi_host.h

## Purpose
`scsi_host.h` defines the low-level SCSI host adapter contract. It includes the `scsi_host_template` callback table, `struct Scsi_Host`, host state machine, host allocation/registration APIs, request blocking, workqueue helpers, and protection-information capability helpers.

## Important APIs/Data Structures
- `enum scsi_timeout_action` tells timeout code whether a command is done, should have its timer reset, or needs EH.
- `struct scsi_host_template` defines driver callbacks for queueing commands, reserved commands, batched doorbells, ioctls, command-private initialization, EH handlers, device/target lifecycle, scanning, queue mapping, polling, DMA drain, BIOS geometry, timeout decisions, host reset, and sysfs attributes.
- Template fields also describe queue depth, reserved commands, scatterlist limits, DMA limits, command-per-LUN, tag policy, host tagsets, blocking defaults, supported modes, and vendor ID.
- `struct Scsi_Host` stores device/target lists, locks, scan mutex, EH queues/thread, tag set, host queue limits, state, protection capabilities, device-model objects, transport data, DMA device, pseudo-device, and driver-private hostdata.
- APIs cover host allocation/add/remove/lookup, scanning, workqueue usage, request block/unblock, busy iteration, state changes, and command completion.

## Control Flow
Low-level drivers fill a host template, allocate a `Scsi_Host`, add it to the device model, and call scanning. SCSI requests are dispatched through `queuecommand()` and completed through `scsi_done()`. Timeouts and failures route into template EH callbacks. Host and device blocking control request dispatch. Removal transitions host state and drains devices, work, and EH.

## Dependencies
The header depends on Linux device model, lists, workqueues, mutexes, seq files, block-mq, and core SCSI definitions.

## Integration Points
This is the primary integration point for every SCSI low-level driver. Transport templates attach through `transportt`; libsas and libiscsi provide template helper callbacks; FC/iSCSI/SAS/SPI/SRP transports store protocol attributes in host/target/device extension areas.

## Risks
Queuecommand semantics are strict: accepted commands must complete, rejected commands must not be touched. EH callbacks run in a special context with no normal queueing. Queue limits and tagset settings must match hardware or commands can overrun resources. State-machine changes must remain synchronized with sysfs and enforcement code.

## Test/Build Signals
Build signals include all low-level SCSI drivers. Runtime signals include host registration, scan success, queuecommand acceptance/rejection, multi-queue mapping, reserved command dispatch, timeout/EH behavior, host blocking/unblocking, removal, and DIF/DIX capability reporting.
