# Research: sources/linux/tools/testing/selftests/sgx/sigstruct.c

## Purpose
This file computes the SGX enclave measurement and fills the sigstruct used to initialize the test enclave.

## Important APIs/data structures
- Public function: `encl_measure`.
- Uses OpenSSL RSA, BIGNUM, EVP SHA-256, and SHA256 APIs.
- Defines `struct q1q2_ctx`, `struct sgx_sigstruct_payload`, `enum mrtags`, `struct mrecreate`, `struct mreadd`, and `struct mreextend`.
- Internal helpers include `calc_q1q2`, `reverse_bytes`, `gen_sign_key`, `mrenclave_ecreate`, `mrenclave_eadd`, `mrenclave_eextend`, and `mrenclave_segment`.

## Control flow
`encl_measure` initializes the sigstruct header/body, loads the embedded RSA key, hashes the enclave creation record and each measured segment page with the SGX MRENCLAVE update format, finalizes `mrenclave`, signs the header/body payload, computes Q1/Q2 values, and converts signature and modulus byte order for the SGX structure.

## Dependencies
The implementation depends on OpenSSL `libcrypto`, the embedded signing key from `sign_key.S`, SGX struct layouts from kernel headers, and the segment table prepared by `load.c`.

## Integration points
`main.c` calls `encl_measure` before `encl_build`, and `load.c` passes the resulting `encl.sigstruct` to `SGX_IOC_ENCLAVE_INIT`. The Makefile links this object with `-lcrypto`.

## Risks
- OpenSSL deprecated APIs are intentionally used with warnings suppressed.
- Measurement order and page flags must match the SGX driver's page-add sequence.
- Endianness conversions for signature, modulus, Q1, and Q2 are easy to break.
- Segment size or measure-flag mistakes can produce an enclave that fails initialization.

## Test/build signals
Build signal is successful compilation and link with OpenSSL. Runtime signals include no crypto error output, successful `SGX_IOC_ENCLAVE_INIT`, and subsequent enclave entry tests passing.
