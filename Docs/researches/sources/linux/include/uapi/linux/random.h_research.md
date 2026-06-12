# Research: sources/linux/include/uapi/linux/random.h

## Purpose
Defines random-device ioctls and vDSO getrandom opaque-parameter structures.

## Important APIs/Data Structures
Exports random pool ioctls such as `RNDGETENTCNT`, `RNDADDTOENTCNT`, `RNDGETPOOL`, `RNDADDENTROPY`, `RNDZAPENTCNT`, `RNDCLEARPOOL`, and `RNDRESEEDCRNG`; `struct rand_pool_info` carries entropy count and buffer size; `struct vgetrandom_opaque_params` describes memory allocation parameters for vgetrandom support.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 7 ioctl-style command encodings. Representative structs: `rand_pool_info`, `vgetrandom_opaque_params`. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_RANDOM_H`, `RNDGETENTCNT`, `RNDADDTOENTCNT`, `RNDGETPOOL`, `RNDADDENTROPY`, `RNDZAPENTCNT`, `RNDCLEARPOOL`, `RNDRESEEDCRNG`, `GRND_NONBLOCK`, `GRND_RANDOM`, `GRND_INSECURE`.

## Control Flow
Privileged userspace can query or modify entropy accounting and add entropy through `/dev/random` ioctls. vDSO setup code can use the opaque-parameter struct to size per-thread/state memory for fast getrandom.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`, `linux/ioctl.h`, `linux/irqnr.h`. Include guard: `_UAPI_LINUX_RANDOM_H`. Representative ioctl commands: `RNDGETENTCNT`, `RNDADDTOENTCNT`, `RNDGETPOOL`, `RNDADDENTROPY`, `RNDZAPENTCNT`, `RNDCLEARPOOL`, `RNDRESEEDCRNG`.

## Integration Points
Used by random-device tools, entropy daemons, CRNG reseed tests, libc/vDSO getrandom support, and kernel random driver ioctl handlers.

## Risks
Entropy-accounting ioctls are security-sensitive and privilege-sensitive. `rand_pool_info` has a flexible array and must be length-checked; vgetrandom sizing fields must remain ABI-stable.

## Test/Build Signals
Signals include random driver ioctl selftests, userspace compile tests, privilege checks for entropy-modifying ioctls, malformed `rand_pool_info` tests, and vgetrandom allocation tests.
