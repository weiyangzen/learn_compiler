# Research: sources/linux/drivers/misc/ibmvmc.h

## Purpose

This header defines the IBM VMC protocol contract shared by the driver implementation and its userspace-facing IOCTL structures. It centralizes buffer/session limits, CRQ message encodings, driver and HMC state enums, and the in-kernel structures used by `ibmvmc.c`.

## Important APIs/Data Structures

- IOCTL constants `VMC_IOCTL_SETHMCID`, `VMC_IOCTL_QUERY`, and `VMC_IOCTL_REQUESTVMC` define the `/dev/ibmvmc` control surface.
- Protocol constants identify CRQ message types such as `VMC_MSG_CAP`, `VMC_MSG_OPEN`, `VMC_MSG_ADD_BUF`, `VMC_MSG_REM_BUF`, and `VMC_MSG_SIGNAL`.
- `enum ibmvmc_states` describes adapter-level progress from initial state through CRQ init, capability exchange, ready, failed, and scheduled reset.
- `enum ibmhmc_states` describes per-HMC connection progress from free to opening, ready, or failed.
- `struct ibmvmc_buffer` stores DMA addresses, local virtual addresses, buffer IDs, payload length, validity, ownership, and free state.
- `struct ibmvmc_admin_crq_msg` and `struct ibmvmc_crq_msg` define the packed protocol messages exchanged on the CRQ transport.
- `struct crq_queue`, `struct crq_server_adapter`, `struct ibmvmc_struct`, `struct ibmvmc_hmc`, and `struct ibmvmc_file_session` model transport, global driver, session, and file state.

## Control Flow

- `ibmvmc.c` uses the limit macros during module parameter validation before allocating HMC state and advertising capabilities.
- Userspace calls IOCTLs encoded here; the driver copies or fills `struct ibmvmc_query_struct` and updates file-session state.
- CRQ messages are interpreted by checking `type`, `status`, HMC index/session fields, buffer IDs, owner, DMA address, and message length.
- Buffer ownership transitions use `VMC_BUF_OWNER_ALPHA` and `VMC_BUF_OWNER_HV` as the logical handoff states between local userspace and the hypervisor endpoint.

## Dependencies

- The header depends on Linux type definitions, character-device declarations, and POWER VIO declarations from `<asm/vio.h>`.
- Endianness annotations in CRQ structures rely on callers converting multi-byte protocol fields correctly with `cpu_to_be*()` and `be*_to_cpu()`.
- It is tightly coupled to `ibmvmc.c`; the structures are not a generic subsystem ABI except for the IOCTL-visible query object and IOCTL numbers.

## Integration Points

- `/dev/ibmvmc` userspace sees the IOCTL numbers and `struct ibmvmc_query_struct`.
- The hypervisor sees the CRQ message layouts and protocol version.
- Module parameters in `ibmvmc.c` are bounded by the min, max, and default constants in this file.

## Risks

- Any layout or constant change can break compatibility with userspace tools or the hypervisor protocol.
- `MAX_BUF_POOL_SIZE` and `MAX_HMCS` size static arrays in session structures; increasing them changes memory footprint and may require protocol negotiation updates.
- Endianness fields are embedded in otherwise byte-oriented structures, so callers must not treat all fields uniformly.

## Test/Build Signals

- Successful compilation of `ibmvmc.c` is the primary build signal for this header.
- IOCTL ABI compatibility can be checked by userspace tools that issue query and request operations.
- Runtime protocol validation is visible through successful capability negotiation and matching buffer IDs/session IDs in CRQ traffic.
