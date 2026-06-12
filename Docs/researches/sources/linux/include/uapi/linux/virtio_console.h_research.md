# Research: sources/linux/include/uapi/linux/virtio_console.h

## Purpose

`virtio_console.h` defines the virtio console and virtio serial port UAPI. It provides feature bits, config-space layout, and control message event IDs for console sizing, multiport operation, and emergency writes.

## Important APIs/Data Structures

- Feature bits: `VIRTIO_CONSOLE_F_SIZE`, `VIRTIO_CONSOLE_F_MULTIPORT`, and `VIRTIO_CONSOLE_F_EMERG_WRITE`.
- `VIRTIO_CONSOLE_BAD_ID` is the invalid port ID value.
- `struct virtio_console_config` exposes columns, rows, maximum number of ports, and emergency write register.
- `struct virtio_console_control` carries a port ID, event type, and event value over control queues.
- Control events include device ready, port add/remove/ready, console-port marking, resize, port open, and port name.

## Control Flow

The device and driver negotiate feature bits, read config for size/max-port/emergency-write support, and exchange `virtio_console_control` messages to announce device readiness, hotplug ports, mark console ports, propagate resize notifications, open/close ports, and send port names.

## Dependencies

The header includes `<linux/types.h>`, `<linux/virtio_types.h>`, `<linux/virtio_ids.h>`, and `<linux/virtio_config.h>`.

## Integration Points

- Guest console/virtio-serial drivers and host emulators use this ABI.
- Multiport events integrate with guest TTY/port registration.
- Emergency write support integrates with crash or early console paths where a direct config register may be used.

## Risks

The config struct is packed and uses virtio-endian fields. Port IDs and event ordering must be handled carefully during hotplug. Size and emergency-write fields are valid only when negotiated. Port names are carried by control messages but the actual string payload is outside this struct.

## Test/Build Signals

Build signals include UAPI and struct layout checks. Runtime tests should negotiate single-port and multiport devices, verify resize events, port add/remove/open/name control flows, invalid ID handling, and emergency write behavior when supported.
