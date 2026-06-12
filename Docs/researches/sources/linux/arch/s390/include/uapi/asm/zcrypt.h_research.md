# Research: sources/linux/arch/s390/include/uapi/asm/zcrypt.h

## Purpose
This header defines the userspace ABI for s390 `zcrypt` devices. It covers RSA accelerator requests, CPRB-style coprocessor requests, EP11 request blocks, and status-matrix query ioctls for crypto cards and domains.

## Important APIs/data structures
Versioning is identified by `ZCRYPT_VERSION`, `ZCRYPT_RELEASE`, and `ZCRYPT_VARIANT`. Core request layouts are `struct ica_rsa_modexpo`, `struct ica_rsa_modexpo_crt`, `struct CPRBX`, `struct ica_xcRB`, `struct ep11_cprb`, `struct ep11_target_dev`, and `struct ep11_urb`. Device-status models include `struct zcrypt_device_status_ext`, `struct zcrypt_device_matrix_ext`, `struct zcrypt_device_status`, and `struct zcrypt_device_matrix`. The ioctl family is anchored by `ZCRYPT_IOCTL_MAGIC` and request codes such as `ICARSAMODEXPO`, `ICARSACRT`, `ZSECSENDCPRB`, `ZSENDEP11CPRB`, `ZCRYPT_DEVICE_STATUS`, `ZCRYPT_STATUS_MASK`, and their older `Z90STAT_*`/`ZDEVICESTATUS` variants.

## Control flow
Userspace prepares one of the request blocks, often with nested userspace pointers to parameter and data buffers, and passes it via the matching ioctl. The kernel driver routes the request to a suitable crypto adapter/domain, then writes results and return/reason codes back into the same control structures. Separate status ioctls return device online/function matrices and per-device queue statistics.

## Dependencies
The header depends on `<linux/ioctl.h>`, `<linux/compiler.h>`, and `<linux/types.h>`. Semantically it depends on s390 AP crypto hardware, CCA/EP11 protocols, and the zcrypt driver.

## Integration points
It integrates with cryptographic middleware, HSM tooling, PKCS#11 or EP11 front ends, and administrative utilities that inspect adapter status or queue depth. The CPRB and EP11 URB structures are the main bridge between generic user-space crypto software and s390 hardware protocols.

## Risks
This ABI is pointer-heavy and packed. Many structures embed `__user *` pointers, big-endian protocol fields, and reserved padding that callers must preserve. There is also parallel support for legacy and extended status ioctls, so tooling must choose the right matrix format and cardinalities (`MAX_ZDEV_*`) for the environment.

## Test/build signals
There are no tests in the header. Build confidence comes from stable structure definitions and ioctl-number availability. Runtime validation depends on successful adapter communication, correct return-code interpretation, and status queries matching actual hardware topology.
