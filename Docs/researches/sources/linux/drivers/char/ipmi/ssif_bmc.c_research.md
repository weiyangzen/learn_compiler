# Research: sources/linux/drivers/char/ipmi/ssif_bmc.c

## Purpose
Implements the BMC-side SSIF slave driver. It exposes a miscdevice that hands full IPMI requests to userspace and returns userspace-supplied responses back to an SMBus master using SSIF single-part or multipart framing.

## Important APIs/data structures
- `struct ssif_bmc_ctx`: central state with the I2C client, miscdevice, state machine, spinlock, waitqueue, timeout timer, request/response buffers, multipart bookkeeping, and busy/abort flags.
- Request/response helpers: `handle_request()`, `complete_response()`, `set_singlepart_response_buffer()`, `set_multipart_response_buffer()`, `calculate_response_part_pec()`.
- State-machine event handlers: `on_write_requested_event()`, `on_write_received_event()`, `on_read_requested_event()`, `on_read_processed_event()`, `on_stop_event()`.
- Userspace file operations: `ssif_bmc_read()`, `ssif_bmc_write()`, `poll`, `open`, `release`.
- Driver entry points: `ssif_bmc_probe()`, `ssif_bmc_remove()`, `ssif_bmc_driver`.

## Control flow
- Probe creates a miscdevice, initializes the state machine, and binds to the I2C slave client.
- SMBus write transactions collect address/command/length/payload/optional PEC into `part_buf`; `validate_request_part()` and `process_request_part()` assemble full IPMI requests.
- Once a complete request arrives, `handle_request()` marks it available to userspace and arms a response timeout.
- Userspace `read()` consumes the request; userspace `write()` supplies the response and clears the busy condition.
- SMBus read transactions stream the response back as single-part or multipart SSIF data, including computed PEC, until `complete_response()` resets state.

## Dependencies
- Linux I2C slave support, miscdevice/file APIs, timers, waitqueues, and `linux/ipmi_ssif_bmc.h`.
- Optional KUnit support is referenced with `CONFIG_SSIF_IPMI_BMC_KUNIT_TEST`.

## Integration points
- Presents a userspace control point instead of registering with the host-side IPMI SMI core.
- Speaks directly to an SMBus master using SSIF protocol details, including PEC and multipart block numbering.

## Risks
- The slave state machine is sensitive to out-of-order SMBus events; invalid sequences move into an aborting state until a new valid start arrives.
- Response timeout recovery is essential because userspace may never answer a request.
- Multipart framing and PEC verification are easy places for interoperability bugs with firmware masters.

## Test/build signals
- Build signals include the `module_i2c_driver()` registration, miscdevice creation, and the conditional KUnit include.
- Runtime signals include poll/read readiness for pending requests, timeout-driven recovery from busy state, and debug logs for unexpected SMBus event ordering.
