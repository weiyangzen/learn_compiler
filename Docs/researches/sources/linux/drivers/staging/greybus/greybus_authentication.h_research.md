# Research: sources/linux/drivers/staging/greybus/greybus_authentication.h

## Purpose
`greybus_authentication.h` defines the userspace ioctl ABI for Greybus Component Authentication Protocol operations: endpoint UID retrieval, IMS certificate retrieval, and challenge authentication.

## Important APIs/Data Structures
- Constants define maximum certificate/signature sizes, certificate classes, authentication types, and result codes.
- `struct cap_ioc_get_endpoint_uid` returns an 8-byte UID.
- `struct cap_ioc_get_ims_certificate` carries certificate class/id inputs and result code, size, and certificate data outputs.
- `struct cap_ioc_authenticate` carries auth type, UID, challenge, result code, response, signature size, and signature.
- Ioctls: `CAP_IOC_GET_ENDPOINT_UID`, `CAP_IOC_GET_IMS_CERTIFICATE`, and `CAP_IOC_AUTHENTICATE`.

## Control Flow
This user header has no executable control flow. It freezes command numbers and packed data layouts shared between kernel and userspace.

## Dependencies
It includes `<linux/ioctl.h>` and `<linux/types.h>` for ioctl macros and fixed-width UAPI types.

## Integration Points
- Firmware core references CAP init/connection functions through `firmware.h`; the actual CAP implementation is outside this file set.
- Userspace authentication tools use this header to format ioctl calls.

## Risks
- All structs are `__packed`; any ABI change must preserve layout or introduce new ioctl numbers.
- Fixed certificate and signature buffers cap maximum sizes; oversized remote data must be rejected or truncated by implementation.
- Result codes are protocol-specific and must be translated consistently by any char-device implementation.

## Test/Build Signals
- UAPI build checks should validate this header is self-contained for userspace inclusion.
- ABI tests should verify ioctl numbers and struct sizes remain stable across architectures.
