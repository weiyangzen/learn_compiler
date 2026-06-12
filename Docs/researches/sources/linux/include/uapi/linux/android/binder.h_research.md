# Research: sources/linux/include/uapi/linux/android/binder.h

## Purpose
`binder.h` defines the Android Binder driver ioctl ABI and in-band command protocol. It is the userspace contract for Binder object transfer, transactions, references, threadpool coordination, freezing, extended errors, and death/freeze notifications.

## Important APIs/Data Structures
Object records include `binder_object_header`, `flat_binder_object`, `binder_fd_object`, `binder_buffer_object`, and `binder_fd_array_object`. The main ioctl buffer is `struct binder_write_read`; versioning uses `struct binder_version` and `BINDER_CURRENT_PROTOCOL_VERSION`. Transaction records include `binder_transaction_data`, security-context and scatter-gather variants, plus pointer/cookie and handle/cookie helper records. Ioctls include `BINDER_WRITE_READ`, `BINDER_SET_CONTEXT_MGR`, `BINDER_VERSION`, node debug queries, freeze controls, spam detection, and extended error retrieval. `binder_driver_return_protocol` defines `BR_*` commands from driver to userspace, and `binder_driver_command_protocol` defines `BC_*` commands from userspace to driver.

## Control Flow
Userspace opens a Binder device, checks protocol version, configures thread limits or context manager state if needed, then repeatedly calls `BINDER_WRITE_READ`. Write buffers contain `BC_*` commands such as transaction, reply, refcount updates, looper registration, and notification acknowledgments. Read buffers return `BR_*` commands such as incoming transactions, replies, refcount requests, spawn-looper requests, death notifications, frozen-state notifications, and errors.

## Dependencies
The header includes `linux/types.h` and `linux/ioctl.h`. It conditionally changes pointer-sized ABI typedefs when `BINDER_IPC_32BIT` is set.

## Integration Points
It is consumed by Android libc/libbinder, service managers, system services, app runtimes, binderfs-created devices, and Binder debug tooling.

## Risks
This is a complex cross-process ABI. 32-bit versus 64-bit pointer sizing, object offset validation, FD fixups, parent buffer fixups, security contexts, transaction flags, and frozen-process behavior are all compatibility-sensitive. Error handling must treat `EINTR` as retryable and `ECONNREFUSED` as terminal for the process.

## Test/Build Signals
Signals include UAPI layout tests for 32-bit and 64-bit Binder, libbinder build/tests, transaction/reply/refcount/death-notification integration tests, binderfs tests, fuzzing of object offsets and buffer sizes, and freeze/spam-detection tests.
