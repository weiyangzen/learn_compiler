# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_hfi.h

## Purpose
`a6xx_hfi.h` defines the firmware ABI for A6xx-family HFI communication. It describes shared queue metadata, message-header bitfields, command and response IDs, packed command payloads, feature IDs, generic table formats, bandwidth/frequency vote helpers, and mitigation table layouts consumed by `a6xx_hfi.c` and GMU code.

## Important APIs/data structures
- `struct a6xx_hfi_queue_table_header`, `struct a6xx_hfi_queue_header`, and `struct a6xx_hfi_queue` define the host/GMU circular queue layout and the driver's local queue bookkeeping.
- Header helpers `HFI_HEADER_ID()`, `HFI_HEADER_SIZE()`, and `HFI_HEADER_SEQNUM()` extract firmware message metadata from the packed first dword.
- `struct a6xx_hfi_msg_response` and `struct a6xx_hfi_msg_error` define GMU-to-host acknowledgement/error responses.
- Host-to-firmware payloads include init, firmware version, performance tables, bandwidth tables, test, ACD, CLX, start, feature control, core firmware start, GX/BW perf vote, and prepare-slumber commands.
- Feature constants under `HFI_H2F_FEATURE_CTRL` enumerate GMU firmware toggles such as DCVS, preemption, IFPC, ACD, LPAC, hardware fence, AQE, soft reset, DCVS profile, and fast context destroy.

## Control flow
- This header has no executable control flow. Its data model drives `a6xx_hfi.c`, where each command struct is zero-initialized, its payload fields are filled, and the `header` field is populated at send time.
- Queue header fields (`read_index`, `write_index`, watermarks, requests, status, IOVA, type) are initialized in `a6xx_hfi_init()` and mutated by host and firmware as messages are transferred.
- Generic `struct a6xx_hfi_table` and trailing flexible `entry[]` enable newer firmware table messages, while fixed structs support older firmware versions.

## Dependencies
- Relies on kernel integer types (`u32`, `u16`, `u8`, `s32`), atomics, spinlocks, `GENMASK()`, `FIELD_PREP()`, `FIELD_MAX()`, and `BIT()` through the including compilation unit's Linux headers.
- Uses `__packed` throughout to match firmware layout instead of compiler-native alignment.
- The queue declarations depend on the driver-side `struct a6xx_hfi_queue` being embedded in `struct a6xx_gmu`.

## Integration points
- Included by `a6xx_gmu.h`/A6xx GPU code paths that need to own HFI queues and by `a6xx_hfi.c` for message construction.
- Constants such as `HFI_COMMAND_QUEUE`, `HFI_RESPONSE_QUEUE`, and `HFI_MAX_QUEUES` must match the queue initialization and firmware's queue table parser.
- The HFI feature IDs bridge higher-level policy decisions, such as IFPC or ACD enablement, to firmware-side feature switches.
- `AB_VOTE()` helpers and mitigation table structs provide shared encodings for bandwidth/current-limit related tables outside this specific source file.

## Risks
- This file is an ABI contract; changing enum-like constants, packed struct layout, or array capacities can silently break firmware communication.
- Fixed-size arrays in performance and bandwidth messages cap table sizes; callers must ensure catalog data stays within those limits.
- Several feature IDs use sparse and high numeric values, so code must not assume dense indexing.
- Because the header relies on types/macros from transitive includes, moving it to new contexts may expose missing include dependencies.

## Test/build signals
- Compile failures in `a6xx_hfi.c` or GMU code catch most renamed fields, constants, and missing macros.
- Runtime HFI exchange validates the ABI indirectly: malformed sizes, wrong IDs, or bad queue layout surface as timeouts, firmware errors, or unexpected response logs.
- Static inspection should verify every packed message's first field remains `u32 header` where `a6xx_hfi_send_msg()` expects to overwrite it.
