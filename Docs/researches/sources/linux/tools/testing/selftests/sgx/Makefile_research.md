# Research: sources/linux/tools/testing/selftests/sgx/Makefile

## Purpose
This Makefile builds the SGX selftest host binary and the freestanding test enclave image.

## Important APIs/data structures
- Sets `top_srcdir`, includes `../lib.mk`, and uses `../x86/check_cc.sh` to gate x86_64 builds.
- Defines `HOST_CFLAGS`, `HOST_LDFLAGS`, `ENCL_CFLAGS`, and `ENCL_LDFLAGS`.
- Produces `$(OUTPUT)/test_sgx` from `main.o`, `load.o`, `sigstruct.o`, `call.o`, and `sign_key.o`.
- Produces `$(OUTPUT)/test_encl.elf` from `test_encl.c` and `test_encl_bootstrap.S`.

## Control flow
Make first checks whether the compiler can build 64-bit x86 code. If so, `all` builds the custom host program and enclave ELF. Host objects use ordinary PIC flags and link against OpenSSL crypto, while the enclave image is built static PIE, freestanding, no standard library, and linked with `test_encl.lds`.

## Dependencies
The build depends on x86_64 compiler support, `objcopy` availability when needed, OpenSSL `libcrypto`, kernel tools headers, SGX UAPI headers included by the sources, and the local signing key PEM embedded by `sign_key.S`.

## Integration points
The Makefile is the build bridge between the kselftest harness and the SGX enclave loader. `test_sgx` is the runnable test binary, while `test_encl.elf` is installed as a test file consumed at runtime by `load.c`.

## Risks
SGX tests are x86_64-only and can be silently omitted when `CAN_BUILD_X86_64` is false. OpenSSL API or linker-script changes can break the host signing path or enclave image layout.

## Test/build signals
Successful build emits `test_sgx`, `test_encl.elf`, and the expected object files under `$(OUTPUT)`. Runtime viability requires the host binary to find `test_encl.elf` and `/dev/sgx_enclave`.
