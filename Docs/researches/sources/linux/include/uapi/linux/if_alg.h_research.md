# Research: sources/linux/include/uapi/linux/if_alg.h

## Purpose
This header defines the AF_ALG socket address and control-message ABI for using kernel crypto algorithms from user space.

## Important APIs and Data Structures
`struct sockaddr_alg` and `sockaddr_alg_new` describe algorithm family, type, feature/mask fields, and algorithm name. `struct af_alg_iv` carries an IV length and variable IV bytes. `ALG_SET_*` constants configure key, IV, operation, AEAD associated-data length, auth size, DRBG entropy, or key-serial lookup. `ALG_OP_ENCRYPT` and `ALG_OP_DECRYPT` select operation direction.

## Control Flow
User space creates an AF_ALG socket, binds it with a `sockaddr_alg`, sets key or algorithm options, accepts an operation socket, sends control messages such as IV/op/auth size, then writes input and reads crypto output.

## Dependencies
It includes `<linux/types.h>`.

## Integration Points
It integrates with the kernel crypto API, user-space crypto libraries, and applications using hash, skcipher, AEAD, RNG, or related algorithm types through sockets.

## Risks
Algorithm type/name strings are fixed-size fields. AEAD operations require correct associated-data and auth-size setup. Key-by-serial use depends on keyring permissions. Callers must handle algorithms missing in the running kernel.

## Test and Build Signals
Build signals include AF_ALG clients compiling. Runtime signals include successful bind/setkey/accept cycles, known-answer encryption/decryption or hash results, and proper errors for unsupported algorithms or invalid control messages.
