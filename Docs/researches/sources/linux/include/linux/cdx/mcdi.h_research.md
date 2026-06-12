# Research: sources/linux/include/linux/cdx/mcdi.h

## Purpose
Declares the CDX Management Controller Diagnostic Interface state machine, command tracking structures, RPC APIs, and buffer field helpers.

## Important APIs/Data Structures
Enums define MCDI mode and command state. `struct cdx_mcdi` stores the interface, ops, remoteproc, rpmsg device/endpoint, and work item. `struct cdx_mcdi_cmd` tracks each outstanding command, reference count, lists, work item, state, input/output buffers, sequence, handle, callback, and return state. `struct cdx_mcdi_iface` stores locking, command list, workqueue, waitqueue, doorbell/sequence ownership, mode, and epoch.

## Control Flow
Callers initialize MCDI, issue synchronous RPCs or process completions, and finish teardown. Commands move through queued, retry, running, cancelled, and finished states while the interface serializes access and routes responses.

## Dependencies
Includes mutex, kref, rpmsg, and CDX bitfield helpers.

## Integration Points
Used by CDX controller management firmware communication, rpmsg transport, remoteproc startup, EDAC protocol helpers, and bus/device configuration.

## Risks
Command lifetime spans lists, workqueues, and callbacks, so reference counting must be exact. Protocol buffer macros assume aligned 16/32-bit fields and 32-bit-aligned 64-bit fields.

## Test/Build Signals
Tests should cover RPC timeout, retry on no resources, cancellation, completion processing, buffer field macros, rpmsg endpoint behavior, and teardown with outstanding commands.
