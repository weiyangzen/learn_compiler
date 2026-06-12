# Research: sources/linux/drivers/media/rc/lirc_dev.c

## Purpose
Implements the LIRC character-device bridge for `rc_dev` instances. It exposes raw mode2 samples, decoded scancodes, and transmit ioctls to userspace through `/dev/lircN` devices.

## Important APIs/Data Structures
- `lirc_raw_event()` fans raw `struct ir_raw_event` samples into per-open-file KFIFOs and BPF hooks.
- `lirc_scancode_event()` timestamps decoded `struct lirc_scancode` values and queues them for readers.
- `lirc_open()`/`lirc_close()` allocate and release `struct lirc_fh`, raw/scancode KFIFOs, and rc-core user references.
- `lirc_transmit()` accepts pulse arrays or scancode transmit requests, validates durations, encodes scancodes with `ir_raw_encode_scancode()`, and calls `rc_dev->tx_ir`.
- `lirc_ioctl()` implements LIRC feature discovery plus send/receive mode, carrier, duty-cycle, wideband, carrier-report, and timeout controls.
- `lirc_register()`/`lirc_unregister()` allocate minors with `ida`, attach `cdev`/`device` state, and wake readers on teardown.
- `rc_dev_get_from_fd()` validates a LIRC fd and returns a referenced `rc_dev` for in-kernel consumers.

## Control Flow
- Module/core init registers the `lirc` class and a character-device major for up to `RC_DEV_MAX` minors.
- Each rc-core device registration creates `lircN`, initializes file-handle lists, and publishes `lirc_fops`.
- Receive events enter from rc-core through `lirc_raw_event()` or `lirc_scancode_event()`, are queued under `lirc_fh_lock`, and wake poll/read waiters.
- Reads dispatch by per-file receive mode: mode2 reads `rawir`; scancode mode reads `scancodes`; blocking reads sleep until data or unregister.
- Writes hold `dev->lock`, validate the selected send mode, call the device transmit callback, then sleep until the requested IR duration has elapsed.
- Unregister removes the cdev/device and wakes open handles with hangup/error so blocked readers can unwind.

## Dependencies
- `rc-core-priv.h` for `struct lirc_fh`, rc-core internals, BPF hook declarations, and registration integration.
- `uapi/linux/lirc.h` for ioctl numbers, mode constants, sample encodings, and `struct lirc_scancode`.
- Kernel `kfifo`, `ida`, `cdev`, waitqueue, poll, mutex, spinlock, and device-class APIs.
- IR encoder/validator helpers such as `ir_raw_encode_scancode()`, `ir_raw_encode_carrier()`, and `rc_validate_scancode()`.

## Integration Points
- The file is the userspace ABI endpoint for raw IR receivers, scancode-only receivers, and raw transmitters registered through rc-core.
- Driver capability bits in `LIRC_GET_FEATURES` are derived from `rc_dev` callbacks such as `tx_ir`, `s_timeout`, `s_tx_carrier`, and `s_carrier_report`.
- It integrates with rc-core open/close reference tracking through `rc_open()` and `rc_close()`.
- BPF consumers receive the original LIRC sample stream through `lirc_bpf_run()` before the per-file FIFO fanout.

## Risks
- The ABI is strict: malformed buffer sizes, unsupported modes, invalid scancodes, or impossible durations must keep returning the documented errors.
- Event delivery is per open file; missing wakeups or FIFO allocation failures can cause userspace hangs or data loss.
- Transmit waits model signal duration after callback return, so callback semantics and duration validation must stay aligned.
- Locking crosses device lifetime, file handles, and userspace copy paths; regressions can deadlock unregister, read, write, or ioctl paths.

## Test/Build Signals
- Build coverage comes from `CONFIG_LIRC`/rc-core compilation and users of `lirc_register()`.
- Runtime checks include opening `/dev/lircN`, `LIRC_GET_FEATURES`, mode switches, blocking/nonblocking reads, and pulse/scancode writes against a TX-capable device.
- Regression tests should exercise unregister while readers are blocked and overflow/timeout raw-event delivery.
