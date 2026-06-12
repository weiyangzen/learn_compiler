# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_adminq.h

## Purpose
This header defines AdminQ ring metadata, command details, event buffers, queue-wide state, error conversion, and a descriptor initialization prototype for the iavf driver.

## Important APIs/Data Structures
- `IAVF_ADMINQ_DESC` indexes a descriptor in a ring's DMA descriptor buffer.
- `IAVF_ADMINQ_DESC_ALIGNMENT` requires 4096-byte descriptor ring alignment.
- `struct iavf_adminq_ring` holds DMA descriptor memory, virtual command/buffer metadata, ASQ/ARQ buffer-info pointers, descriptor count, RX buffer length, and ring indices.
- `struct iavf_asq_cmd_details` carries optional callback, cookie, flag overrides, async/postpone controls, and optional writeback descriptor.
- `IAVF_ADMINQ_DETAILS` indexes ASQ command detail entries.
- `struct iavf_arq_event_info` is the caller-facing ARQ event envelope.
- `struct iavf_adminq_info` groups ASQ/ARQ rings, queue sizes, firmware/API versions, mutexes, and last AQ statuses.
- `iavf_aq_rc_to_posix` maps AdminQ handler and firmware return codes into Linux negative errno values.
- `IAVF_AQ_LARGE_BUF` and `IAVF_ASQ_CMD_TIMEOUT` define indirect buffer threshold and synchronous command timeout.

## Control Flow
- This header has inline error-conversion flow only. `iavf_aq_rc_to_posix` treats AdminQ timeout as `-EAGAIN`, range-checks firmware return codes, and maps known AQ return codes to POSIX errno.
- The structures here drive the initialization, send, clean, receive, and shutdown flows implemented in `iavf_adminq.c`.

## Dependencies
- Includes OS dependency, iavf status, and AdminQ command ABI headers.
- Relies on `struct libie_aq_desc` and `enum libie_aq_err` from the shared Intel AdminQ definitions.

## Integration Points
- Included by AdminQ implementation, common AQ command helpers, and code that needs to create direct command descriptors or consume ARQ events.
- `struct iavf_hw` contains `struct iavf_adminq_info`, making these definitions part of the hardware abstraction.

## Risks
- Descriptor/detail indexing macros assume correctly allocated and typed backing memory.
- The POSIX mapping table must stay aligned with firmware AQ return-code enum ordering.
- Timeout conversion bypasses firmware `aq_rc`; callers should preserve both handler status and `asq_last_status` when diagnosing failures.

## Test/Build Signals
- Compile failures indicate ABI type mismatch with libie AdminQ or missing status definitions.
- Runtime validation comes from correct AdminQ command error reporting, descriptor allocation alignment, and ARQ/ASQ ring behavior.
