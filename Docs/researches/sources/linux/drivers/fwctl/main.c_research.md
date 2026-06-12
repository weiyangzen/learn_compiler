# Research: sources/linux/drivers/fwctl/main.c

## Purpose
- Implements the core fwctl character-device framework for scoped userspace firmware RPC access.
- Provides allocation, registration, open-context lifetime management, ioctl dispatch, device nodes, and tainting for high-risk debug write access.

## Important APIs/Data Structures
- `struct fwctl_ucmd` carries a parsed ioctl command, userspace buffer pointer, and open context.
- `union fwctl_ucmd_buffer` stores stack copies of supported ioctl payloads.
- `struct fwctl_ioctl_op` defines ioctl number, full/minimum struct size, and executor function.
- Exported provider APIs are `_fwctl_alloc_device()`, `fwctl_register()`, and `fwctl_unregister()`.

## Control Flow
- Module init allocates a character-device major range and registers class `fwctl`; device nodes are created as `fwctl/<devname>`.
- Open validates registration under `registration_lock`, allocates a provider-sized `fwctl_uctx`, calls `ops->open_uctx()`, tracks it on `uctx_list`, and pins the device.
- Ioctl dispatch validates command numbers, user-provided struct size, copies extensible structs with `copy_struct_from_user()`, and executes info or RPC under a registration read lock.
- RPC commands enforce maximum input/output sizes, validate scopes, taint the kernel for debug write scopes, call provider `fw_rpc()`, and copy response data to userspace.
- Unregister removes the cdev, destroys all open contexts under locks, and nulls `ops` so lingering file descriptors return `-ENODEV`.

## Dependencies
- Depends on Linux cdev/class APIs, IDA minor allocation, copy-to/from-user helpers, rwsems, mutexes, and fwctl UAPI.
- Provider drivers must supply `struct fwctl_ops` with context size, device type, open/close hooks, optional info, and required RPC callback.

## Integration Points
- Vendor drivers embed `struct fwctl_device` and import the `FWCTL` namespace.
- Userspace communicates through `FWCTL_INFO` and `FWCTL_RPC` ioctl contracts.
- Kernel taint `TAINT_FWCTL` records use of debug write access.

## Risks
- Scope enforcement is split between core and providers; the core handles broad policy while providers must validate command-specific semantics.
- `MAX_RPC_LEN` protects allocations, but providers still need their own firmware-specific size checks.
- Unregister intentionally allows file descriptors to survive after provider removal, so all paths must respect `ops == NULL`.

## Test/Build Signals
- Build success verifies current UAPI struct layouts and exported namespace symbols.
- Runtime signals include `/dev/fwctl/fwctlN` creation, zero-padded info data, extensible ioctl size handling, taint on debug-write scopes, and `-ENODEV` after provider unregister.
