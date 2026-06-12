# Research: sources/linux/drivers/edac/versalnet_edac.c

## Purpose
`versalnet_edac.c` is the EDAC driver for AMD Versal NET DDRMC5 controllers. Unlike the older Versal driver, it does not read controller registers directly from the application CPU. Instead it boots/attaches to a remote R5 processor, sets up an RPMsg/MCDI control path, receives firmware-packaged error and address-decoder data, reconstructs physical addresses for DDR5 CE/UE events, reports them through EDAC, and escalates uncorrectable pages to the generic memory-failure machinery.

## Important APIs/Data Structures
- `struct mc_priv` is the driver-wide context: it stores the assembled error message, current decoded ECC status, MCDI/RPMsg transport state, an array of raw register snapshots, cached ADEC register sets for up to eight controllers, and one `mem_ctl_info *` per controller.
- `union ecc_error_info` and `struct ecc_status` model the encoded CE/UE location data coming from firmware.
- `get_ddr_info()` parses one controller’s packed error-register array and determines which channel and error vector are valid.
- `convert_to_physical()` is the core address-decoder routine. It reconstructs row/column/bank/group/rank/lrank placement from firmware-supplied ADEC registers, then applies interleave and high-memory offset rules to derive a physical address.
- `handle_error()` reports CE/UE events and calls `memory_failure()` for uncorrectable pages when available.
- `setup_mcdi()`, `mcdi_request()`, and `get_ddr_config()` establish the firmware RPC path and populate the cached decoder tables.
- `rpmsg_cb()` is both the RPMsg receive callback and the high-level error dispatcher for MCDI responses and asynchronous RAS events.
- `init_one_mc()` creates one EDAC controller object per enabled DDRMC5 instance.

## Control Flow
- `mc_probe()` resolves the remote processor phandle, boots the R5 with `rproc_boot()`, allocates the shared private state, registers the RPMsg driver, sets up MCDI, caches decoder data for all possible controllers, and then initializes EDAC controllers via `init_versalnet()`.
- `rpmsg_probe()` creates the RPMsg endpoint named `"error_ipc"` and binds the already-allocated shared `mc_priv` to the RPMsg device.
- `setup_mcdi()` initializes the MCDI client object and fetches DDR configuration/ADEC tables for each of the eight possible controllers.
- `init_one_mc()` looks at the cached config for a controller, skips disabled/unknown-width instances, allocates a dedicated `mem_ctl_info`, fabricates a standalone device object, sets DDR5 capabilities, and registers it with EDAC.
- At runtime, `rpmsg_cb()` first distinguishes MCDI responses from asynchronous firmware error notifications. For split notifications it reassembles the raw register buffer across multiple messages.
- For error IDs `18` and `19`, it treats the message as DDRMC5 CE or UE, clears the shared `ecc_status`, iterates all controllers, calls `get_ddr_info()` on each controller’s register block, and reports any valid error through `handle_error()`.
- `handle_error()` emits EDAC events and, for UEs, derives the page frame and calls `memory_failure(MF_ACTION_REQUIRED)` if that kernel feature is enabled.
- `mc_remove()` unregisters the RPMsg driver, removes all MCs, shuts down the R5, and tears down the MCDI client.

## Dependencies
- Strongly depends on remoteproc, RPMsg, the `cdx_mcdi` firmware transport, and RAS event logging (`log_non_standard_event()`).
- Uses EDAC core APIs for controller lifecycle and error reporting.
- Depends on `CONFIG_MEMORY_FAILURE` for the page-poison escalation path.
- Requires AMD/Xilinx-specific RPMsg protocol contracts: raw register ordering, controller count, error IDs, and ADEC payload shapes are all firmware-defined.

## Integration Points
- Registered as a platform driver for `"xlnx,versal-net-ddrmc5"`, but operational readiness also depends on a remote R5 processor and the RPMsg `"error_ipc"` channel.
- Bridges firmware-originated RAS messages into one EDAC controller per enabled MC5 instance.
- Uses the same callback for both non-standard platform RAS events and firmware MCDI command responses, so transport and error reporting are intertwined.
- Integrates with generic Linux memory poisoning by invoking `memory_failure()` after reporting uncorrectable DDR5 errors.

## Risks
- The driver’s correctness depends on firmware message formats remaining stable; the raw index-based parsing is compact but fragile.
- `mc_priv->dwidth` is shared across all controllers, while width is detected per controller during `init_one_mc()`; that is workable only if all active controllers share width, otherwise later error decoding could use the wrong width multiplier.
- The RPMsg reassembly path uses shared buffers and partial-length accounting, so out-of-order or malformed fragments would corrupt subsequent decode.
- Controller device objects are manually allocated and registered, increasing teardown sensitivity compared with ordinary `devm_` probe paths.
- Probe success is contingent on remote processor boot and RPMsg/MCDI readiness, so driver availability is more distributed than local-register EDAC implementations.

## Test/Build Signals
- Build-time signals include dependencies on RPMsg, remoteproc, `cdx_mcdi`, and the platform OF match table.
- Runtime success requires R5 boot, RPMsg endpoint creation, successful MCDI config fetches, and `edac_mc_add_mc()` for each enabled controller.
- UE handling has an observable side effect beyond EDAC logs: successful `memory_failure()` should poison the reported page frame.
- The callback also logs non-DDR firmware events through `log_non_standard_event()`, giving broader RAS coverage than just memory ECC.
