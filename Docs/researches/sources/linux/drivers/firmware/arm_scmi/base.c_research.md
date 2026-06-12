# Research: sources/linux/drivers/firmware/arm_scmi/base.c

## Purpose

This file implements the SCMI Base protocol. It discovers firmware vendor identity, implementation version, supported protocol list, agent names, and Base protocol error notifications, then records revision information for the SCMI core.

## Important APIs/Data Structures

- `enum scmi_base_protocol_cmd` defines Base commands such as vendor discovery, protocol listing, agent discovery, and error notifications.
- `struct scmi_msg_resp_base_attributes`, `scmi_msg_resp_base_discover_agent`, and `scmi_msg_base_error_notify` model Base command payloads.
- `struct scmi_base_error_notify_payld` and `struct scmi_base_error_report` support notification report conversion.
- `scmi_base_protocol_init()` is the Base protocol instance initializer.
- `base_protocol_events` describes the Base error event, source count, queue size, and event operations.
- `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER(base, scmi_base)` registers the protocol implementation.

## Control Flow

- Initialization obtains the shared revision area, stores protocol major/minor from `ph->version`, and sets it as protocol private data.
- `scmi_base_attributes_get()` fetches numbers of implemented protocols and agents.
- Vendor, sub-vendor, and implementation version helpers issue individual SCMI transfers and store results in the revision structure.
- `scmi_base_implementation_list_get()` iteratively calls `BASE_DISCOVER_LIST_PROTOCOLS`, validates returned payload sizes, copies protocol IDs, and resets RX length between loops.
- The initializer records implemented protocols via `scmi_setup_protocol_implemented()`, logs firmware identity, and optionally discovers each agent name for debug output.
- Error notification operations enable/disable `BASE_NOTIFY_ERRORS` and convert firmware notification payloads into timestamped reports.

## Dependencies

- Depends on SCMI core transfer APIs exposed through `struct scmi_protocol_handle` and its `xops`/`hops`.
- Depends on `common.h`, `notify.h`, and public SCMI protocol definitions.
- Uses endian and unaligned helpers, device-managed allocation, logging, and math helpers such as `round_up()`.

## Integration Points

- Base protocol discovery informs the SCMI core which other protocols are implemented by firmware.
- The revision area returned by `scmi_revision_area_get()` is shared with the SCMI driver and clients that query firmware identity.
- Notification integration registers Base error events with the SCMI notification framework.
- Other SCMI protocol/device creation paths depend on the implemented-protocol bitmap set here.

## Risks

- `BASE_DISCOVER_LIST_PROTOCOLS` replies are variable length; malformed `num_ret` or truncated RX lengths can otherwise overflow or misreport supported protocols.
- Protocol and agent discovery errors after attributes are mostly non-fatal, so logs may be the only signal for incomplete metadata.
- Error notification payloads can contain many message reports; `cmd_count` must remain bounded by payload size and the declared maximum.

## Test/Build Signals

- Build signal: the Base protocol compiles into `scmi-module` and registers through the SCMI protocol macro.
- Runtime signal: initialization logs SCMI protocol version, vendor/sub-vendor, firmware version, protocol count, and agent count.
- Failure signals include `-EPROTO` for malformed protocol list replies and missing implemented protocols after Base discovery.
