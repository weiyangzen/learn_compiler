# Research: sources/linux/samples/rust/rust_misc_device.rs

## Purpose
Demonstrate a Rust misc device with read/write buffers and ioctl commands.

## Important APIs/Data Structures
Uses `MiscDeviceRegistration<RustMiscDevice>`, `MiscDevice`, per-open `Pin<KBox<RustMiscDevice>>`, `Mutex<Inner>`, `KVVec<u8>`, `IovIterSource/Dest`, and ioctl command constants for hello/get/set value.

## Control Flow
Module init registers `/dev/rust-misc-device`. Each open allocates per-file state. `write_iter` replaces the buffer and resets file position; `read_iter` reads from it. `ioctl` dispatches hello, get value, and set value commands using user-slice readers/writers. Drop logs per-open cleanup.

## Dependencies
Requires Rust kernel support and miscdevice infrastructure.

## Integration Points
Connects miscdevice registration, per-file private data, vectored I/O, ioctl encoding, user access, and mutex state.

## Risks
The device stores buffer contents per open, which may surprise users expecting global state. Unknown ioctls return `ENOTTY`.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_MISC_DEVICE`; the embedded C example describes expected `/dev/rust-misc-device` ioctl behavior.
