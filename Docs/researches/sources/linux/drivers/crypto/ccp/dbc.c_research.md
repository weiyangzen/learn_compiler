# Research: sources/linux/drivers/crypto/ccp/dbc.c

## Purpose
Implements Dynamic Boost Control (DBC) userspace access on top of the AMD PSP. It exposes `/dev/dbc`, marshals DBC nonce/UID/parameter requests into PSP mailbox messages, and normalizes PSP error codes into Linux errno values.

## Important APIs/Data Structures
- `dbc_dev_init()` allocates the device state, chooses the transport path, probes availability, and registers the misc device.
- `dbc_ioctl()` is the only userspace entrypoint and handles `DBCIOCNONCE`, `DBCIOCUID`, and `DBCIOCPARAM`.
- `struct psp_dbc_device` carries the selected mailbox buffer, payload/status pointers, a mutex, and the miscdevice registration.
- `error_codes[]` maps PSP-specific status values to host errno values when mailbox transport returns `-EIO`.

## Control Flow
- Initialization allocates one page for `union dbc_buffer`, then selects either extended mailbox transport (`psp_extended_mailbox_cmd()`) or platform-access transport (`psp_send_platform_access_msg()`) based on `psp->capability.dbc_thru_ext`.
- `dbc_dev_init()` sends an initial nonce request as a capability probe; `-EACCES` is treated as "already authenticated" rather than fatal.
- Each ioctl copies a fixed userspace structure into the shared mailbox payload, sets `payload_size`, sends the correct PSP subcommand, then copies the updated payload back out.
- `send_dbc_parameter()` chooses GET or SET mailbox commands from the `msg_index` embedded in the userspace payload.

## Dependencies
- Depends on `dbc.h` for the device structure and mailbox union.
- Uses both PSP transport layers: direct extended mailbox commands and platform-access commands.
- Depends on UAPI definitions in `uapi/linux/psp-dbc.h` for ioctl numbers and user payload formats.

## Integration Points
- Wired from PSP core init in `psp-dev.c` after platform-access setup.
- Exposes a root-only misc device (`mode 0600`) named `dbc`.
- Shares the single mailbox page across all ioctls, serialized by `ioctl_mutex`.

## Risks
- The same shared buffer is reused for all requests, so missing locking would corrupt concurrent transactions; this file handles that with `ioctl_mutex`.
- DBC availability is inferred by an active probe during init, so transport changes or PSP firmware behavior changes can alter whether `/dev/dbc` appears.
- Error normalization only covers known status codes; unknown firmware statuses bubble up as raw `-EIO`.

## Test/Build Signals
- `BUILD_BUG_ON(sizeof(union dbc_buffer) > PAGE_SIZE)` constrains the mailbox payload model.
- Successful init is observable as `/dev/dbc` registration and a debug log marking DBC available or unavailable.
- Runtime validation is concentrated in ioctl structure size and `msg_index` selection rather than extensive self-test logic.
