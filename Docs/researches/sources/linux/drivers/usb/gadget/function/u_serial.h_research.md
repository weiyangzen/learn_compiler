# Research: sources/linux/drivers/usb/gadget/function/u_serial.h

## Purpose
This header defines the public interface for USB gadget serial/TTY utility support.

## Important APIs and Data Structures
`MAX_U_SERIAL_PORTS` sets the maximum number of dynamic ttyGS lines. `struct f_serial_opts` stores a function instance, port number, protocol, mutex, and instance count for serial function configuration. `struct gserial` embeds `struct usb_function`, stores the active internal `gs_port`, IN/OUT endpoints, CDC line coding, and protocol callbacks for connect, disconnect, and break signaling. The header declares request allocation helpers, line allocation/free helpers, optional console attributes, and connect/disconnect/suspend/resume helpers.

## Control Flow
Serial-like function drivers allocate a tty line, set up a `gserial` object with endpoints and callbacks, and call `gserial_connect()` when USB endpoints are active. TTY users interact with `/dev/ttyGS*` through the implementation in `u_serial.c`. On unbind or configuration change, drivers call `gserial_disconnect()` and eventually free the allocated line.

## Dependencies
The header depends on USB composite and USB CDC definitions. Internal `struct gs_port` remains opaque to users.

## Integration Points
CDC ACM and other serial gadget functions include this header to reuse TTY device management while keeping descriptor and control-protocol handling in their own files.

## Risks
Drivers must allocate a valid port before connecting and must not reuse a busy port. Endpoint descriptors must be configured before `gserial_connect()`. Line coding is cached through disconnect/connect and must be synchronized by protocol drivers.

## Test and Build Signals
Compile serial-function users against these prototypes. Runtime validation includes line allocation, endpoint connection, TTY open/write/read, protocol callback invocation, suspend/resume handling, and line cleanup on function removal.
