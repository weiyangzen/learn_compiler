# Research: sources/linux/drivers/cdx/controller/cdx_rpmsg.c

## Purpose
This file implements the RPMsg transport used by the CDX controller to communicate with firmware on a remote processor. It attaches to an R5 remoteproc, registers an RPMsg driver for the `mcdi_ipc` channel, and feeds received messages into the generic MCDI engine.

## Important APIs/data structures
- `cdx_rpmsg_send()`: serializes MCDI header and payload into a single RPMsg message.
- `cdx_setup_rpmsg()` / `cdx_destroy_rpmsg()`: controller-facing transport lifecycle functions.
- `cdx_rpmsg_probe()` / `cdx_rpmsg_remove()`: RPMsg channel lifecycle.
- `cdx_rpmsg_cb()`: RPMsg receive callback that forwards payloads into `cdx_mcdi_process_cmd()`.
- `cdx_attach_to_rproc()` / `cdx_detach_to_r5()`: remoteproc attach/detach helpers.

## Control flow
- `cdx_setup_rpmsg()` first boots/attaches to the remote processor via the `xlnx,rproc` phandle, then registers an RPMsg driver and initializes deferred work.
- When an `mcdi_ipc` RPMsg channel appears, `cdx_rpmsg_probe()` creates a dedicated endpoint, stores the `rpmsg_device`, and schedules work.
- The scheduled work calls `cdx_rpmsg_post_probe()`, which finally registers the controller with the CDX bus and triggers enumeration.
- Incoming RPMsg messages go through `cdx_rpmsg_cb()`, which validates length and hands them to the MCDI response parser.
- Remove flushes pending work, unregisters the controller via `cdx_rpmsg_pre_remove()`, destroys the endpoint, unregisters the RPMsg driver, and detaches from the remote processor.

## Dependencies
- RPMsg and remoteproc subsystems.
- Device tree phandle parsing for the remote processor reference.
- `mcdi.c` response handling.

## Integration points
- This is the transport bridge between platform probe in `cdx_controller.c` and the generic MCDI command engine.
- The RPMsg channel name `mcdi_ipc` is the discovery contract with firmware.
- The remoteproc boot step makes controller enumeration dependent on the state of the R5 firmware image.

## Risks
- The code stores the controller pointer in `cdx_rpmsg_id_table[0].driver_data`, which is effectively global mutable state; concurrent instances would be fragile.
- RPMsg endpoint creation failure prevents controller registration entirely.
- `cdx_attach_to_rproc()` uses `rproc_boot()` but teardown uses `rproc_detach()`, so correctness depends on the remoteproc API’s attach/boot semantics for this platform.

## Test/build signals
- Built with `CONFIG_CDX_CONTROLLER` and its selected RPMsg/remoteproc dependencies.
- Runtime validation is successful remoteproc boot, RPMsg driver registration, creation of the `mcdi_ipc` endpoint, and receipt of MCDI responses without `len > MCDI_BUF_LEN` failures.
