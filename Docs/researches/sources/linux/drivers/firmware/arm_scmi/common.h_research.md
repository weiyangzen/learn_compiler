# Research: sources/linux/drivers/firmware/arm_scmi/common.h

## Purpose

This header defines internal SCMI core contracts shared by the driver, transports, protocol implementations, notifications, raw mode, and debug support. It centralizes error mapping, message header packing, bus declarations, transport descriptors, shared-memory/message operations, debug counters, and transport-driver helper macros.

## Important APIs/Data Structures

- `enum scmi_error_codes` and `scmi_to_linux_errno()` translate SCMI firmware status codes to Linux errors.
- Header bit masks plus `pack_scmi_header()` and `unpack_scmi_header()` encode/decode SCMI message IDs, types, tokens, and protocol IDs.
- `struct scmi_chan_info`, `struct scmi_transport_ops`, and `struct scmi_desc` describe transport channels and capabilities.
- Raw transfer helpers declare direct xfer acquisition, channel lookup, inflight registration, and response waiting.
- `enum debug_counters` and `struct scmi_debug_info` support optional debugfs metrics.
- `struct scmi_shared_mem_operations`, `struct scmi_message_operations`, and `struct scmi_transport_core_operations` define reusable datagram operations for transports.
- `DEFINE_SCMI_TRANSPORT_DRIVER()` scaffolds transport platform drivers that instantiate the core `arm-scmi` platform device.

## Control Flow

- Protocol and transport code include this header to share constants and function prototypes.
- Core code packs outgoing message headers before transport submission and unpacks incoming headers from responses or notifications.
- Transport selection logic uses `is_polling_required()`, `is_transport_polling_capable()`, and `is_polling_enabled()` to decide whether polling can service a channel.
- Debug counter helpers increment or decrement atomic counters only when `CONFIG_ARM_SCMI_DEBUG_COUNTERS` is enabled.
- The transport driver macro allocates an `arm-scmi` platform device, copies a transport descriptor into platform data, parents it to the transport device, and registers a devm cleanup action.

## Dependencies

- Depends on Linux device, completion, hashtable, list, module, refcount, spinlock, unaligned access, and bitfield helpers.
- Depends on public `<linux/scmi_protocol.h>` plus internal `protocols.h` and `notify.h`.
- Depends on transport implementations providing operations matching the declared function pointer tables.

## Integration Points

- Exposes `scmi_bus_type`, device create/destroy APIs, and protocol acquire/release APIs used across SCMI core and clients.
- Defines the transport ABI between the SCMI core and mailbox, SMC, virtio, optee, and other transport backends.
- Provides shared-memory and message datagram operation getters consumed by transport implementations.
- Exposes notification instance data access and inflight-count helpers to notification/raw/debug components.

## Risks

- Header packing masks define the wire ABI; a shift or mask change would break SCMI command routing.
- The transport operations table is broad and optional fields alter runtime behavior; descriptors must accurately advertise polling, atomic, timeout, and message size capabilities.
- Static inline debug helpers silently no-op unless configured, so code must not rely on counters for correctness.
- Macro-generated platform-driver code hides control flow and cleanup details; transport authors must pass descriptors and core-op pointers with correct lifetime.

## Test/Build Signals

- Build signal: all SCMI protocol and transport files compile against this shared ABI.
- Runtime signal: message tokens, protocol IDs, and response matching work across selected transports.
- Debug signal: when debug counters are enabled, `scmi_debug_info` counters reflect sent, failed, timeout, response, and inflight transfer activity.
- Failure signals include bad-message traces, polling unsupported counters, and protocol errors from malformed header or transport metadata.
