# Research: sources/linux/tools/hv/hv_fcopy_uio_daemon.c

## Purpose

`hv_fcopy_uio_daemon.c` implements Hyper-V host-to-guest file copy over the UIO-backed VMBus fcopy channel.

## Important APIs and Data Structures

- `get_ring_buffer_size()` discovers the channel ring size from the fcopy VMBus sysfs channel `ring` file.
- `hv_fcopy_create_file()`, `hv_copy_data()`, and `hv_copy_finished()` implement file lifecycle operations from host messages.
- `vmbus_prep_negotiate_resp()` negotiates integration-component framework and fcopy service versions.
- `fcopy_pkt_process()` decodes VMBus channel packets, handles negotiate and fcopy messages, and sends responses with `rte_vmbus_chan_send()`.
- `struct vmbus_br` from `vmbus_bufring.h` wraps mapped TX/RX rings.

## Control Flow

`main()` optionally daemonizes, discovers ring size and UIO device, maps the combined ring, sets up TX and RX buffer rings, unmasks RX interrupts, then waits on the UIO fd with `pread()`. For each notification it receives a raw VMBus packet, processes negotiation or file operations, writes a response into the TX ring, and signals the host by writing to the UIO fd.

## Dependencies

The daemon depends on Hyper-V fcopy sysfs paths, `/dev/uio*`, Linux Hyper-V UAPI message structs, VMBus ring helpers from `vmbus_bufring.c`, syslog, locale/wide-character handling, and filesystem permissions to create target files/directories.

## Integration Points

It is built by `tools/hv/Makefile` on x86/x86_64 and communicates with the Hyper-V host through the fcopy service GUID under `/sys/bus/vmbus/devices/...`.

## Risks

The UTF-16 conversion replaces non-ASCII characters with `X`, so filenames can be lossy. Path creation and overwrite flags are host-controlled and must be trusted only within the intended guest-service model. Ring parsing relies on packet lengths and `desc` buffer sizing; malformed channel data should be bounded by existing length checks.

## Test and Build Signals

Build success requires Hyper-V UAPI headers and x86 intrinsics used by the ring code. Runtime signals include syslog startup, successful ring-size discovery, fcopy IC version negotiation, created target files, and host-visible completion statuses.
