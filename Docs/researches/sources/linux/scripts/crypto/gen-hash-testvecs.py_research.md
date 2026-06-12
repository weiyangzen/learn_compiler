# Research: sources/linux/scripts/crypto/gen-hash-testvecs.py

## Purpose
This generator emits deterministic C test vectors for kernel hash, MAC, and universal-hash implementations. It supports hashlib algorithms plus AES-CMAC, GHASH, NH, Poly1305, POLYVAL, SHA3/SHAKE, BLAKE2, and SM3-specific behavior.

## Important APIs/Data Structures
`DATA_LENS` defines canonical message lengths. `rand_bytes()` is a reproducible LCG data source shared with C tests. Classes `AesCmac`, `Poly1305`, `Ghash`, and `Polyval` provide test-only implementations. Helper functions include `hash_init()`, `compute_hash()`, `print_static_u8_array_definition()`, `gen_unkeyed_testvecs()`, and algorithm-specific extra vector generators.

## Control Flow
The script requires exactly one algorithm argument. It prints C comments, dispatches by algorithm, and emits arrays or consolidated digests. Generic algorithms get unkeyed vectors plus HMAC vectors; special algorithms generate additional stress vectors for variable output sizes, keyed BLAKE2, all-ones Poly1305/GHASH/POLYVAL, or NH.

## Dependencies
It uses Python `hashlib`, `hmac`, `sys`, and `cryptography` AES/CMAC. It depends on Python's support for requested hashlib algorithms such as SM3 or SHAKE.

## Integration Points
The output is intended for kernel crypto library test sources. The deterministic LCG avoids storing large input buffers while allowing C tests to reconstruct data exactly.

## Risks
The hand-written Poly1305, GHASH, POLYVAL, and NH implementations are straightforward but not optimized; correctness is critical because they are used as reference vector sources. Some APIs, especially hashlib algorithms, vary by Python/OpenSSL build. `print_static_u8_array_definition()` prints declarations where `name` may include array dimensions.

## Test/Build Signals
Signals are stable output for each algorithm, no import failures, and successful compilation of generated C snippets. Strong checks include comparing selected vectors against independent implementations and running kernel crypto self-tests for each generated algorithm.
