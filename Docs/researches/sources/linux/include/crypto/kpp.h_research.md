# Research: sources/linux/include/crypto/kpp.h

## Purpose
This public header defines the crypto key-agreement primitive API used for algorithms such as DH and ECDH.

## Important APIs and Data Structures
`struct kpp_request` contains source/destination scatterlists, input/output lengths, and async request state. `struct crypto_kpp` is the transform handle. `struct kpp_alg` defines set-secret, generate-public-key, compute-shared-secret, max-size, init, and exit callbacks. `struct kpp_secret` describes encoded secret metadata and includes type constants.

## Control Flow
Consumers allocate a KPP transform, set a secret, allocate or initialize a request, attach input/output scatterlists, and invoke public-key generation or shared-secret computation. Completion follows the standard crypto async callback path.

## Dependencies
The header depends on Linux crypto core, atomics, container helpers, and slab allocation.

## Integration Points
ECDH/DH providers expose their operations through this API, and higher-level protocols use it to derive shared secrets. Internal KPP headers extend it for registration and templates.

## Risks
Requests must provide correctly sized scatterlists and secret encodings. Shared-secret output may be shorter than max size if the algorithm specifies leading-zero behavior. Async users must keep request buffers alive until completion.

## Test and Build Signals
Signals include DH/ECDH known-answer tests, request allocation/free tests, async completion tests, secret-format validation, and max-output-size checks.
