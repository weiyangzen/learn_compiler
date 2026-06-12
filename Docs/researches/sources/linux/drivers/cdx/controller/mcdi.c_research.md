# Research: sources/linux/drivers/cdx/controller/mcdi.c

## Purpose
This file implements the generic Management Controller Driver Interface engine used by the CDX controller. It manages command queueing, serialization, sequence tracking, synchronous and asynchronous completion, timeout handling, response parsing, and failure mode transitions independent of the underlying transport.

## Important APIs/data structures
- `cdx_mcdi_init()` / `cdx_mcdi_finish()`: allocate and tear down the internal `struct cdx_mcdi_iface`.
- `cdx_mcdi_rpc()`: synchronous command API exported to callers.
- `cdx_mcdi_rpc_async()`: asynchronous API for queued command dispatch.
- `cdx_mcdi_process_cmd()`: entry point for transport code to hand in a firmware response.
- `cdx_mcdi_wait_for_quiescence()`: drain helper used during controller removal.
- Internal state centers on `struct cdx_mcdi_iface`, `struct cdx_mcdi_cmd`, command lists, sequence ownership arrays, ordered workqueue, and cleanup lists.

## Control flow
- `cdx_mcdi_init()` allocates `cdx->mcdi`, creates an ordered workqueue, initializes the interface lock, list heads, and wait queue, and starts in `MCDI_MODE_EVENTS`.
- Callers submit commands through `cdx_mcdi_rpc()` or `cdx_mcdi_rpc_async()`. Both paths allocate a `cdx_mcdi_cmd`; the sync path also allocates wait-state and blocks on a wait queue.
- `cdx_mcdi_rpc_async_internal()` queues command work onto the ordered workqueue.
- `cdx_mcdi_cmd_work()` assigns a handle, links the command into `cmd_list`, and either starts it immediately or marks it queued depending on doorbell and sequence availability.
- `cdx_mcdi_send_request()` builds an MCDI v2 header, computes payload checksum bits, records sequence ownership, and calls the transport-specific `mcdi_request` callback.
- Transport callbacks later invoke `cdx_mcdi_process_cmd()`, which locates the command by sequence and finishes it through `cdx_mcdi_complete_cmd()`.
- Completion either retries queue-full commands, removes finished commands, wakes synchronous waiters, or invokes deferred async completers via a cleanup list outside the interface mutex.
- Timeout or fatal transport failure drives `cdx_mcdi_mode_fail()`, which stops new work and cancels outstanding commands.

## Dependencies
- Public CDX MCDI types from `<linux/cdx/mcdi.h>`.
- Protocol constants and field macros from `mcdid.h` and `mc_cdx_pcol.h`.
- Transport-supplied callbacks in `struct cdx_mcdi_ops`, provided here by the RPMsg-backed controller code.

## Integration points
- `cdx_controller.c` uses `cdx_mcdi_init()`, `cdx_mcdi_finish()`, and `cdx_mcdi_wait_for_quiescence()`.
- `cdx_rpmsg.c` feeds responses into `cdx_mcdi_process_cmd()`.
- `mcdi_functions.c` issues typed management commands through `cdx_mcdi_rpc()`.

## Risks
- The engine assumes one outstanding transport doorbell at a time and serializes heavily around global interface state; transport or firmware reordering outside that model could break matching.
- Timeout handling transitions the entire interface into fail mode, cancelling all queued work, so one bad command can take down the management path.
- Sequence ownership and kref-based lifetime management are correct-by-convention and nontrivial; leaks or use-after-free bugs would be subtle here.
- The file includes many networking headers that are largely incidental to this subset, which increases maintenance surface without obvious local benefit.

## Test/build signals
- Exported symbols and compile success across controller code are build signals.
- Runtime health is visible through timeout logs, hex-dump debug traces, and absence of `MCDI_MODE_FAIL` transitions.
- Practical validation is successful synchronous RPCs for enumeration and clean quiescence during remove.
