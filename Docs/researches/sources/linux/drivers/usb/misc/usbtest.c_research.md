# Research: sources/linux/drivers/usb/misc/usbtest.c

## Purpose

`usbtest.c` is a USB core and host-controller test driver. It binds to known USB test firmwares or a module-parameter-selected generic device, exposes one usbfs ioctl entry point, and runs numbered tests covering control transfers, bulk/interrupt/isochronous I/O, scatter-gather, queueing, unlink paths, endpoint halt behavior, unaligned buffers, and data-toggle synchronization.

## Important APIs and Data Structures

- `struct usbtest_param_32` and `struct usbtest_param_64` define the ioctl ABI for test number, iterations, length, vary, sglen, and returned duration.
- `struct usbtest_info` describes device capabilities: endpoint numbers, autoconfiguration, control OUT support, ISO support, interrupt support, and default altsetting.
- `struct usbtest_dev` stores the USB interface, selected pipes/descriptors, per-device test lock, and scratch buffer.
- URB helpers include `simple_alloc_urb`, `complicated_alloc_urb`, `iso_alloc_urb`, `simple_io`, `test_queue`, and `test_unaligned_bulk`.
- Test orchestration is centered in `usbtest_ioctl` and `usbtest_do_ioctl`.

## Control Flow

Probe selects a `usbtest_info` entry from the ID table or validates generic module parameters, allocates device state and scratch buffer, discovers endpoints either from fixed endpoint numbers or descriptor autoconfiguration, stores interface data, and logs available test categories. The USB driver's `unlocked_ioctl` receives usbfs ioctl requests, normalizes 64-bit-compatible parameters into the 32-bit structure when needed, locks the per-device mutex, resets the configured altsetting when required, records start time, dispatches the selected test, and writes duration back to the caller.

The numbered test switch covers NOP; simple bulk writes/reads; variable-length bulk; scatter-gather bulk; Chapter 9 descriptor/control sanity checks; queued control URBs; sync/async unlink tests; endpoint halt set/clear; vendor control OUT loopback; queued ISO transfers; odd-address bulk/control/ISO tests; queued unlink; interrupt I/O; bulk performance queues; and clear-toggle synchronization. Common helpers allocate URBs with guard bytes for unaligned tests, fill deterministic data patterns, verify inbound buffers, queue and resubmit URBs, and report protocol or host-controller errors through device logs.

## Dependencies

The file depends on the USB core, usbfs driver ioctl path, URBs, scatter-gather APIs, timers, completions, spinlocks, mutexes, module parameters, descriptor helpers, and standard USB Chapter 9 request definitions. Several tests require cooperating device firmware such as Linux Gadget Zero, EZ-USB test firmware, or Intel-style vendor control loopback behavior.

## Integration Points

- USB ID table includes EZ-USB devices, dedicated USB test firmware, Linux Gadget Zero, Linux user-mode test drivers, optional Keyspan/iBOT entries, and a generic module-parameter match.
- Module parameters include `alt`, `pattern`, `realworld`, `force_interrupt`, `vendor`, and `product`.
- User space triggers tests through `USBTEST_REQUEST_32` or compat `USBTEST_REQUEST_64` ioctls via usbfs.
- Endpoint discovery integrates with interface alternate settings and optional bulk, interrupt, and isochronous descriptors.

## Risks

The driver intentionally stresses host-controller and device error paths, so tests can hang or block disconnect-sensitive usbfs paths; the source warns that unplug during ioctl can block hub work until userspace exits. Some tests assume firmware behavior, such as bulk source/sink, ISO endpoints, or vendor control loopback, and return `-EOPNOTSUPP` or protocol errors otherwise. High iteration counts, large sglen values, and ISO queues consume memory and bandwidth. Several comments mark missing checks, including scatter-gather data verification and broader control-boundary testing.

## Test and Build Signals

Build signal is successful compilation of the USB test driver. Runtime success is a bound test device, capability log showing available control/bulk/ISO/interrupt tests, ioctl return zero, and populated duration fields. Expected negative signals include `-EOPNOTSUPP` for unsupported tests, `-EINVAL` for invalid parameters, Chapter 9 descriptor failures, URB timeout/unlink errors, guard-byte mismatches, endpoint halt verification failures, and ISO error rates above the allowed threshold.
