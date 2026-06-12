# Research: sources/linux/arch/s390/include/uapi/asm/uvdevice.h

## Purpose
This header defines the ioctl ABI for the s390 Ultravisor device (`uv`). It exposes request envelopes, attestation payloads, supported-call bitmaps, and size ceilings for secret-management and attestation operations.

## Important APIs/data structures
`struct uvio_ioctl_cb` is the common ioctl envelope with flags, Ultravisor return codes, userspace argument address, and argument length. Request-specific payloads include `struct uvio_attest` and `struct uvio_uvdev_info`. The ioctl family is described by `UVIO_TYPE_UVC`, `enum UVIO_IOCTL_NR`, `UVIO_IOCTL(nr)`, and the named request macros `UVIO_IOCTL_UVDEV_INFO`, `UVIO_IOCTL_ATT`, `UVIO_IOCTL_ADD_SECRET`, `UVIO_IOCTL_LIST_SECRETS`, `UVIO_IOCTL_LOCK_SECRETS`, and `UVIO_IOCTL_RETR_SECRET`. Capability helpers are `UVIO_SUPP_CALL()` and the `UVIO_SUPP_*` bit macros.

## Control flow
Userspace fills a request-specific structure, points `uvio_ioctl_cb.argument_addr` at it, sets `argument_len`, and issues one of the `UVIO_IOCTL_*` calls. The driver copies the argument, performs the matching Ultravisor call, updates `uv_rc`/`uv_rrc`, and optionally fills output buffers referenced by the nested structure.

## Dependencies
The header depends only on `<linux/types.h>`, keeping the ABI lightweight. The real semantic dependencies are the Ultravisor calling model and the `uv` driver implementation.

## Integration points
It integrates with attestation tooling, secure-secret provisioning flows, guest/host UV management utilities, and discovery code that checks `supp_uvio_cmds`/`supp_uv_cmds` before attempting a request.

## Risks
This ABI uses raw userspace addresses inside nested payloads and large caller-controlled lengths, so size validation and zeroed reserved fields matter. The comments also warn that the published max lengths are only generous upper bounds, not guarantees that the Ultravisor itself will accept buffers that large.

## Test/build signals
There are no tests in this header. Build confidence comes from successful inclusion and stable structure layout. Runtime confidence depends on ioctl handlers validating lengths, reserved bytes, and support bitmaps correctly.
