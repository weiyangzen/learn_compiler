# Research: sources/linux/drivers/misc/nsm.c

## Purpose
`nsm.c` is the virtio driver for Amazon Nitro Secure Module devices. It exposes raw NSM CBOR messages through `/dev/nsm` and registers a hardware RNG provider backed by the NSM `GetRandom` command.

## Important APIs/data structures
`struct nsm` stores the virtio device, single virtqueue, serialization mutex, command completion, misc device, hwrng, and reusable `struct nsm_msg`. Request and response buffers are `struct nsm_data_req` and `struct nsm_data_resp`. The user ABI is `NSM_IOCTL_RAW` with `struct nsm_raw` from `<uapi/linux/nsm.h>`. Minimal CBOR helpers parse byte arrays for the hwrng response.

## Control flow
Probe allocates `struct nsm`, initializes the single virtqueue with `nsm_vq_callback()`, initializes locking, registers the hwrng, then registers `/dev/nsm`. Raw ioctl copies the user request into the shared message buffer, sends request and response scatterlists through the virtqueue, waits up to two minutes, validates returned buffers, copies a truncated response to user space, and returns the updated descriptor. RNG reads build a hard-coded CBOR `GetRandom` request, send it through the same locked path, parse the expected CBOR map prefix, decode the byte array, and copy random bytes to the hwrng caller.

## Dependencies
The driver depends on virtio core/config, virtio IDs, miscdevice, hwrng, completions, scatterlists, user-copy helpers, and the NSM UAPI header. It matches `VIRTIO_ID_NITRO_SEC_MOD`.

## Integration points
The misc device provides raw command access to user space. The hwrng subsystem consumes `nsm_rng_read()` as `"nsm-hwrng"` with quality 1000. Virtqueue callbacks signal command completion.

## Risks
The driver serializes all requests through one reusable message buffer and mutex, so long NSM commands block RNG and raw ioctls. Timeout cleanup drains any returned buffers, but device-side state after timeout may still be ambiguous. CBOR parsing is intentionally minimal and only supports the `GetRandom` response shape; malformed responses return errors.

## Test/build signals
Build requires virtio and hwrng support. Runtime signals include virtio device match, virtqueue creation, `/dev/nsm` registration, successful `NSM_IOCTL_RAW` round trips, `hwrng_register()` success, and entropy reads returning CBOR random data.
