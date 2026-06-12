# Research: sources/linux/drivers/s390/char/uvdevice.c

## Purpose
`uvdevice.c` provides a misc character device that exposes selected s390 Ultravisor calls to userspace through validated ioctls. It copies user arguments into kernel memory, performs basic UAPI size and reserved-field checks, issues UV calls, and copies UV return codes and response data back to userspace.

## Important APIs/Data Structures
The ioctl dispatch uses `struct uvio_ioctl_cb` and ioctl numbers from `asm/uvdevice.h`. `ioctl_nr_to_uvc_bit[]` maps user ioctls to UV facility bits for supported-command reporting. `uvdev_info` reports supported uvdevice commands. Operation-specific data includes `struct uvio_attest`, `struct uv_cb_attest`, `struct uv_cb_guest_addr`, `struct uv_secret_list`, `struct uv_cb_nodata`, and `struct uv_cb_retr_secr`.

## Control Flow
Module initialization is gated by `S390_CPU_FEATURE_UV`, computes supported ioctl bits from `uv_info.inst_calls_list`, and registers a misc device named by `UVIO_DEVICE_NAME`. Every ioctl first passes through `uvio_copy_and_check_ioctl()`, which validates direction, type, number, size, flags, reserved bytes, and copies the control block. Dispatch then calls the handler for device info, attestation, add secret, list secrets, lock secrets, or retrieve secret. Successful handlers update `uv_rc` and `uv_rrc`, and the modified control block is copied back to userspace.

Attestation allocates buffers for ARCB, measurement, optional additional data, builds a retrieve-attestation UV control block, calls `uv_call_sched()`, and copies measurement/config UID/additional data back. Secret operations allocate bounded buffers, issue the corresponding UV call, and use sensitive freeing for retrieved secret data.

## Dependencies
The driver depends on s390 UV architecture support (`asm/uv.h`), `asm/uvdevice.h` UAPI definitions, miscdevice registration, cpufeature module matching, user-copy helpers, `kvzalloc`/`kvfree_sensitive`, and UV call helpers such as `uv_call()`, `uv_call_sched()`, `uv_list_secrets()`.

## Integration Points
Userspace tools open the misc device and issue UVIO ioctls. The supported-command mask is derived from firmware-reported UV installed-call bits. Protected guest secret and attestation workflows consume the returned UV return and reason codes rather than relying on Linux errno for UV-level failures.

## Risks
This is a security-sensitive userspace-to-firmware bridge. Argument length bounds and reserved-field checks prevent kernel memory misuse but intentionally leave most semantic validation to UV. Copying output buffers after UV calls must respect user-provided lengths. Secret retrieval must avoid leaking freed data. The supported-command mapping must stay synchronized with UAPI ioctl numbering and UV command bit definitions.

## Test/Build Signals
Build coverage requires s390 UV support and the uvdevice UAPI headers. Runtime signals include misc device registration only on UV-capable systems, `UVDEV_INFO` reporting expected supported bits, invalid ioctl fields returning `-ENOIOCTLCMD` or `-EINVAL`, attestation/list/add/lock/retrieve handlers returning Linux success while propagating UV `rc/rrc`, and no data copied beyond user-supplied buffers.
