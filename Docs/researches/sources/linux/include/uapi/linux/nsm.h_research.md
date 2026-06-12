# Research: sources/linux/include/uapi/linux/nsm.h

## Purpose
This header defines the userspace ioctl ABI for raw AWS Nitro Secure Module messages. It exposes a bounded request/response buffer contract for privileged callers.

## Important APIs/Data Structures
`NSM_MAGIC` identifies the ioctl family. `NSM_REQUEST_MAX_SIZE` and `NSM_RESPONSE_MAX_SIZE` define maximum raw message sizes. `struct nsm_iovec` carries a userspace virtual address and length. `struct nsm_raw` pairs request and response iovecs. `NSM_IOCTL_RAW` is an `_IOWR` ioctl over `struct nsm_raw`.

## Control Flow
Userspace prepares a request buffer and response buffer, places their addresses and lengths into `struct nsm_raw`, and calls `NSM_IOCTL_RAW`. The kernel reads the request and writes the raw NSM response. The header notes that raw messages are available only with `CAP_SYS_ADMIN`.

## Dependencies
The header includes `<linux/ioctl.h>` and `<linux/types.h>`. It relies on fixed-width UAPI integer types to keep pointer-sized values stable across ABI boundaries.

## Integration Points
The ABI integrates with the NSM character device driver and privileged userspace tooling for Nitro enclave or Nitro security module operations. It is intentionally raw, so higher-level message formats are outside this header.

## Risks
The iovec `addr` fields are raw userspace virtual addresses represented as `__u64`; compatibility code must handle 32-bit callers correctly. Buffer lengths must respect the max-size constants. Because the ioctl is raw and privileged, validation failures or capability checks are expected integration points.

## Test/Build Signals
Build coverage comes from compiling a program that includes the header and constructs `struct nsm_raw`. Runtime signals include ioctl rejection for unprivileged callers, validation of overlarge request/response buffers, and successful request/response exchange for valid privileged use.
