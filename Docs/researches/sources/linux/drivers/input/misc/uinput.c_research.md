# Research: sources/linux/drivers/input/misc/uinput.c

## Purpose
User-level input device driver. It exposes `/dev/uinput`, allowing userspace to create virtual input devices, inject events, and service force-feedback upload/erase requests.

## Important APIs/Data Structures
`struct uinput_device` contains the backing `input_dev`, state machine (`UIST_NEW_DEVICE`, `UIST_SETUP_COMPLETE`, `UIST_CREATED`), event ring buffer, wait queues, FF request slots, locks, and maximum FF effects. `struct uinput_request` represents pending `UI_FF_UPLOAD`/`UI_FF_ERASE`. File operations implement open/read/write/poll/ioctl/release.

## Control Flow
Open allocates a new per-file device. Setup happens through legacy write of `uinput_user_dev` or ioctls such as `UI_DEV_SETUP`, `UI_ABS_SETUP`, and `UI_SET_*BIT`. `UI_DEV_CREATE` validates absolute axes/MT slots/FF settings, installs event/FF callbacks, and registers input. Writes after creation inject input events, preserving userspace timestamps only if recent and not future. Reads drain kernel-to-userspace events such as FF requests. FF upload/erase queues an `EV_UINPUT` request, waits up to 30 seconds, and completes when userspace issues matching END ioctls. Destroy/release unregisters or frees the device and flushes outstanding requests.

## Dependencies
Depends on miscdevice infrastructure, input core, input compatibility helpers, force-feedback, MT helpers, user-copy APIs, wait queues, spinlocks, mutexes, and optional compat ioctl support.

## Integration Points
Registers as misc minor `UINPUT_MINOR` with aliases `devname:uinput`. It bridges userspace virtual-device managers to the kernel input subsystem.

## Risks
State and request lifetimes are concurrency-sensitive; destroy must race safely with FF request submission. Event ring size is only 16 and can overwrite unread events. Custom FF waveforms are rejected. ABI compatibility depends on correct variable-size ioctl handling.

## Test/Build Signals
Build requires input misc/uapi headers. Runtime validation should cover legacy and modern setup, ABS validation failures, MT slot limits, event injection timestamps, blocking/nonblocking read/poll, FF upload/erase completion, compat ioctls, and teardown with pending requests.
