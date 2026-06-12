# Research: sources/linux/tools/testing/selftests/sgx/main.c

## Purpose
This is the SGX selftest runner. It initializes a signed test enclave, locates the SGX vDSO entry point, and validates ordinary enclave calls, vDSO register handling, PTE and EPCM permission behavior, dynamic page addition, dynamic TCS creation, and SGX2 page removal.

## Important APIs/data structures
- Uses the `enclave` fixture with `struct encl` and `struct sgx_enclave_run`.
- Provides vDSO symbol parsing helpers `vdso_get_dyntab`, `vdso_get_dyn`, `vdso_get_symtab`, `elf_sym_hash`, and `vdso_symtab_get`.
- Uses `setup_test_encl`, `encl_get_tcs_offset`, `encl_get_data_offset`, `ENCL_CALL`, and `EXPECT_EEXIT`.
- Exercises SGX ioctls such as `SGX_IOC_ENCLAVE_RESTRICT_PERMISSIONS`, `SGX_IOC_ENCLAVE_MODIFY_TYPES`, and `SGX_IOC_ENCLAVE_REMOVE_PAGES`.

## Control flow
The fixture teardown deletes any created enclave. Individual tests call `setup_test_encl`, which loads, measures, builds, maps segments, and resolves `__vdso_sgx_enter_enclave`. Basic tests perform buffer put/get operations through the enclave. Permission tests modify PTE or EPCM permissions and expect specific vDSO exception reports. SGX2 tests add pages by fault/EACCEPT flows, create and remove a dynamic TCS, trim pages, and verify invalid access or missing EACCEPT cases.

## Dependencies
Runtime depends on x86 SGX hardware, `/dev/sgx_enclave`, SGX vDSO support, CPUID SGX and SGX2 feature bits for advanced tests, OpenSSL-generated sigstruct data from `sigstruct.c`, and a correctly built `test_encl.elf`.

## Integration points
This file is the consumer of `load.c`, `sigstruct.c`, `call.S`, `defines.h`, `main.h`, and the enclave-side operation handlers in `test_encl.c`. It is the binary entry point through `TEST_HARNESS_MAIN`.

## Risks
- Many tests depend on precise exception vector, error code, and address reporting from the vDSO.
- SGX2 tests are expected to skip on systems without kernel or hardware support.
- Address calculations depend on the ELF layout and segment order established by the enclave linker script.
- Oversubscription tests can be slow because heap size is based on total EPC memory.

## Test/build signals
Build signal is a linked `test_sgx` binary. Runtime signals are kselftest pass/skip/fail lines for enclave tests; common skips include missing SGX2 ioctls, missing SGX2 hardware, or failure to create executable SGX mappings.
