# Research: sources/linux/include/linux/platform_data/cros_ec_commands.h

## Purpose
This header is the ChromeOS Embedded Controller host-command protocol catalog. It defines the numeric command IDs, version masks, memory-map offsets, packed request/response payloads, status codes, feature bits, host-event bits, and USB-PD/MKBP/motion-sense command payloads that AP-side drivers use when talking to the EC firmware.

## Important APIs/data structures
- Protocol constants include `EC_PROTO_VERSION`, `EC_MEMMAP_*`, `EC_PROTO2_*`, `EC_HOST_EVENT_MASK()`, and command IDs such as `EC_CMD_GET_VERSION`, `EC_CMD_GET_FEATURES`, `EC_CMD_MOTION_SENSE_CMD`, `EC_CMD_HOST_EVENT`, `EC_CMD_REBOOT_EC`, and the USB-PD command range around `0x0100`.
- Core wire records include `struct ec_lpc_host_args`, `struct ec_host_request`, `struct ec_host_response`, `struct ec_host_request4`, and `struct ec_host_response4`; their fields carry command, version, data length, checksum, and result metadata.
- `enum ec_status`, `enum host_event_code`, `enum ec_feature_code`, and many command-specific enums model firmware result codes, asynchronous event sources, advertised capabilities, and subcommand selectors.
- Command payload families are grouped by subsystem: flash protection/update, PWM/fan/backlight, lightbar/LED, motion sense FIFO, thermal thresholds, host events, GPIO/I2C passthrough, charge/battery, CEC/audio codec, reboot/panic, USB-PD, RWSIG/EFS, CBI, and uptime logging.

## Control flow
AP callers construct a command using an `EC_CMD_*` ID, choose a supported command version with the `EC_VER_*`/version-mask helpers, serialize one of the matching `ec_params_*` payloads, and expect a matching `ec_response_*` payload. The transport layer validates protocol framing and exposes the EC firmware result through `enum ec_status`, while higher-level drivers interpret subsystem-specific response fields and asynchronous host/MKBP events.

## Dependencies
The file depends on Linux bit and type helpers for fixed-width fields and masks, and it deliberately uses packed/aligned protocol structs so the layout matches EC firmware ABI expectations. It is included by `cros_ec_proto.h` and sensorhub platform data in this work item, making it the shared contract for both generic EC transport and EC sensor FIFO handling.

## Integration points
- Generic EC transport code sends and receives these payloads through `struct cros_ec_command` in `cros_ec_proto.h`.
- Sensor drivers consume motion-sense structures such as `struct ec_params_motion_sense`, `struct ec_response_motion_sense`, and FIFO info/data responses.
- USB Type-C/PD, power-supply, keyboard, fan, thermal, GPIO, I2C passthrough, CEC, and firmware-management drivers bind their command handling to the command IDs and payload shapes defined here.

## Risks
The primary risk is ABI drift: changing field order, size, alignment, command numbers, or enum values can break communication with EC firmware. Variable-length payloads and versioned structs require callers to size buffers carefully and check supported versions before assuming newer fields exist. Event masks are bit-position sensitive, so off-by-one use of host-event helpers can cause missed wakeups or spurious notifications.

## Test/build signals
A useful build signal is that all EC consumers compile with this header's packed/aligned structs and fixed-width types. Runtime validation comes from successful `GET_PROTOCOL_INFO`, `GET_CMD_VERSIONS`, `GET_FEATURES`, event retrieval, and subsystem command exchanges; negative paths should verify unsupported command versions return EC result errors rather than transport failures.
