# Research: sources/linux/tools/testing/selftests/sgx/defines.h

## Purpose
This header centralizes SGX selftest constants, attributes, kernel SGX header includes, and the operation protocol shared between the host test and the enclave code.

## Important APIs/data structures
- Defines `PAGE_SIZE`, `PAGE_MASK`, and local attribute helpers `__aligned`, `__packed`, `__used`, and `__section`.
- Includes SGX kernel and UAPI headers from `arch/x86/include`.
- Defines `enum encl_op_type` with buffer, address, EACCEPT, EMODPE, TCS init, and NOP operations.
- Defines operation payload structs such as `encl_op_put_to_buf`, `encl_op_get_from_addr`, `encl_op_eaccept`, `encl_op_emodpe`, and `encl_op_init_tcs_page`.

## Control flow
There is no runtime control flow in the header. It provides the numeric operation type and struct layout contract consumed by host tests in `main.c` and dispatched inside `test_encl.c`.

## Dependencies
The header depends on fixed SGX UAPI structure definitions from the x86 kernel headers and on C compiler support for GNU attributes.

## Integration points
`main.c`, `load.c`, `sigstruct.c`, and `test_encl.c` include this file. The most important integration contract is that host-filled operation structs must match the enclave-side dispatch table and memory-copy logic exactly.

## Risks
Changing enum order or struct field layout breaks host to enclave calls. The header uses relative includes into the kernel source tree, so moving the selftest directory or changing header layout affects compilation.

## Test/build signals
Build signal is successful compilation of both host and enclave sources. Runtime signal is correct enclave operation dispatch, visible through buffer round trips, page access tests, and SGX2 EACCEPT/EMODPE operations.
