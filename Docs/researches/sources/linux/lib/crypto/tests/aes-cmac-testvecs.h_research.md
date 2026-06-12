# Research: sources/linux/lib/crypto/tests/aes-cmac-testvecs.h

## Purpose
This header supplies AES-CMAC hash-style test vectors for the AES CBC-MAC KUnit suite.

## Important APIs/Data Structures
It defines `hash_testvecs[]`, whose entries include plaintext length/data and expected AES-CMAC digest fields expected by `hash-test-template.h`.  It also defines `hash_testvec_consolidated[AES_BLOCK_SIZE]`, a consolidated digest used by the template's seeded/randomized aggregate checks.

## Control Flow
There is no executable control flow.  Including test code iterates over these vectors through the generic hash test template after binding AES-CMAC compatibility macros.

## Dependencies
It depends on AES block-size constants and the local expectations of `hash-test-template.h`.  It is included by `aes_cbc_macs_kunit.c`.

## Integration Points
`aes_cbc_macs_kunit.c` exposes AES-CMAC as a fixed-key hash and includes this header before the template.  The vectors complement explicit RFC 4493, RFC 3566, and RFC 3610 tests in the C file.

## Risks
The vectors are tied to the deterministic fixed test key initialized by the suite; changing key generation or template semantics requires regenerating expected values.  Because the data is static, mistakes in expected digests can make good implementations fail or bad ones pass for narrow cases.

## Test/Build Signals
Successful compilation confirms the vector structure matches the template.  Passing the `aes_cbc_macs` KUnit suite validates the vectors against the current AES-CMAC implementation.
