# Research: sources/linux/tools/testing/selftests/sgx/sign_key.S

## Purpose
This assembly file embeds the PEM private key used to sign the test enclave.

## Important APIs/data structures
- Places data in `.rodata`.
- Exports `sign_key` and `sign_key_end`.
- Uses `.incbin "sign_key.pem"` to include the key bytes.

## Control flow
There is no executable control flow. The assembler emits a read-only byte range bracketed by two global symbols.

## Dependencies
It depends on `sign_key.pem` being present in the SGX selftest directory and on the host linker preserving the global symbols.

## Integration points
`sigstruct.c` computes the embedded key length from `sign_key_end - sign_key`, reads the PEM with OpenSSL, and signs the enclave measurement. The Makefile compiles this source into `sign_key.o` and links it into `test_sgx`.

## Risks
Missing, malformed, or incompatible PEM data prevents sigstruct generation. Because the key is linked into the test binary, path and build-directory handling for `.incbin` must remain stable.

## Test/build signals
Build signal is successful assembly into `sign_key.o`. Runtime signal is successful `gen_sign_key()` and enclave signature generation in `encl_measure`.
