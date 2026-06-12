# Research: sources/linux/drivers/s390/crypto/zcrypt_msgtype50.h

## Purpose
This header declares the message type 50 zcrypt interface for CEXxA accelerator operations.

## Important APIs/Data Structures
It defines `MSGTYPE50_NAME`, `MSGTYPE50_VARIANT_DEFAULT`, `MSGTYPE50_CRB3_MAX_MSG_SIZE`, and `MSGTYPE_ADJUSTMENT`. It declares `get_rsa_modex_fc()`, `get_rsa_crt_fc()`, `zcrypt_msgtype50_init()`, and `zcrypt_msgtype50_exit()`.

## Control Flow
There is no executable flow in the header. The declared function-class helpers classify RSA request sizes in the implementation, and init/exit register or unregister the message type operations.

## Dependencies
The prototypes reference `struct ica_rsa_modexpo` and `struct ica_rsa_modexpo_crt`, which are expected from zcrypt ABI headers included before or alongside this header.

## Integration Points
CEX queue setup and zcrypt request-distribution code use the message type name/variant and helper prototypes to connect accelerator queues with type 50 operations.

## Risks
`MSGTYPE50_CRB3_MAX_MSG_SIZE` must match the largest concrete message structure. If it drifts, AP message buffer sizing can reject valid requests or permit overflow in the implementation.

## Test/Build Signals
Compile checks that type 50 users see consistent names, variants, and helper signatures. Runtime validation is tied to message type 50 registration and RSA request execution.
