# Research: sources/linux/drivers/char/ipmi/kcs_bmc_cdev_ipmi.c

## Purpose
Implements a userspace-facing IPMI-over-KCS bridge on the BMC side. It exposes a misc character device per KCS channel and translates host KCS traffic into request/response buffers that a userspace BMC daemon can read and write.

## Important APIs/data structures
- `struct kcs_bmc_ipmi`: per-instance object holding the `kcs_bmc_client`, phase/error state, request/response buffers, waitqueue, mutex/spinlock, and `miscdevice`.
- KCS protocol engine: `kcs_bmc_ipmi_handle_cmd()`, `kcs_bmc_ipmi_handle_data()`, `kcs_bmc_ipmi_force_abort()`.
- File operations: `kcs_bmc_ipmi_open`, `read`, `write`, `poll`, `release`, `ioctl`.
- Driver hooks: `kcs_bmc_ipmi_add_device()` and `kcs_bmc_ipmi_remove_device()`.

## Control flow
- On module init, the file registers itself as a KCS BMC consumer driver.
- For each discovered channel, `add_device()` allocates buffers, registers a miscdevice like `ipmi-kcs<channel>`, and prepares the client callback.
- Host-side IBF interrupts enter `kcs_bmc_ipmi_event()`, which inspects status and advances the phase machine through write-start, request accumulation, readback, or abort handling.
- Userspace `read()` blocks until a full host request is assembled, then copies the buffered request out and transitions to `KCS_PHASE_WAIT_READ`.
- Userspace `write()` provides the response payload, which moves the state to `KCS_PHASE_READ` and starts draining bytes back to the host as it issues `READ_BYTE`.

## Dependencies
- `linux/ipmi_bmc.h` ioctl definitions, miscdevice/file APIs, and the common KCS BMC client layer.

## Integration points
- Consumes `kcs_bmc_enable_device()`/`disable_device()` to become the active channel client.
- Presents a per-channel miscdevice interface for userspace IPMI services.

## Risks
- Protocol correctness depends on tight phase transitions; unexpected host commands force abort/error state.
- Buffer sizes are fixed at `KCS_MSG_BUFSIZ`; oversize requests abort the KCS transaction.
- Userspace responsiveness matters because the host blocks in `WAIT_READ` until a response is written.

## Test/build signals
- Build signals are the module init/exit hooks and the miscdevice registration path.
- Runtime signals include channel-specific misc nodes, `EPOLLIN` readiness for pending requests, and error returns like `-EOVERFLOW`, `-EINVAL`, or forced-abort ioctls.
