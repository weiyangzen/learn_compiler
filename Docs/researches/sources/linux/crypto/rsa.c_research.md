# Research: sources/linux/crypto/rsa.c

## Purpose
Implements the core RSA `akcipher` algorithm using MPI arithmetic. It supports public-key encryption/verification style exponentiation, private-key CRT-based decryption/signing style exponentiation, FIPS-aware key-length and exponent checks, and raw BER/ASN.1 key installation through helper routines.

## Important APIs/data structures
`struct rsa_mpi_key` stores modulus, public exponent, private exponent, and CRT factors as MPIs. Important helpers include `rsa_check_payload()`, `_rsa_enc()`, `_rsa_dec_crt()`, `rsa_enc()`, `rsa_dec()`, `rsa_check_key_length()`, `rsa_check_exponent_fips()`, and the key-management functions later in the file that parse `struct rsa_key` material into MPIs and attach it to a transform context.

## Control flow
Public operations read the source integer from an input scatterlist, validate that it is strictly between 1 and `n - 1`, compute `m^e mod n`, and write the result back to the destination SG. Private operations similarly parse the ciphertext, then use CRT decomposition with `dp`, `dq`, `p`, `q`, and `qinv` to reconstruct `c^d mod n` efficiently. Key setup checks modulus length against an allowed set, applies stricter FIPS rules where enabled, validates the public exponent, and frees or replaces any existing MPI state as keys are changed.

## Dependencies
Depends on the kernel MPI library, the internal RSA key parsing helpers, the generic `akcipher` and algorithm-registration APIs, and FIPS-mode policy state. Scatterlist MPI read/write helpers are also central because the implementation speaks raw big integers rather than protocol-level padded messages.

## Integration points
This is the raw RSA engine underneath higher-level wrappers such as `rsa-pkcs1pad.c` and `rsassa-pkcs1.c`. It also consumes parsed ASN.1 key data from `rsa_helper.c`, making the helper/parser layer and this MPI engine the two halves of RSA support in the directory.

## Risks
Raw RSA is unforgiving: key validation, payload-range checks, and sign handling all need to be exact. The implementation intentionally rejects borderline values like 0, 1, and `n - 1`, which is sensible for modern guidance but can surprise callers expecting the looser RFC bounds. Any MPI or CRT bug would compromise correctness across all wrapped RSA modes.

## Test/build signals
Build signals include clean linkage against MPI and the internal RSA helpers. Runtime validation should cover key installation in normal and FIPS modes, correct exponentiation for known vectors, expected rejection of invalid payloads, and interoperability with the PKCS #1 padding and RSASSA wrappers layered above this raw engine.
