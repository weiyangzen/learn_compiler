# Research: sources/linux/tools/testing/selftests/sgx/test_encl.c

## Purpose
This is the freestanding C body of the test enclave. It dispatches host-supplied operation records to simple memory, EACCEPT, EMODPE, and dynamic TCS setup routines.

## Important APIs/data structures
- Defines the enclave buffer `encl_buffer[8192]` in `.data.encl_buffer`.
- Defines local `enum sgx_enclu_function` values for `EACCEPT` and `EMODPE`.
- Implements operation handlers for buffer get/put, arbitrary address get/put, NOP, EACCEPT, EMODPE, and TCS initialization.
- Uses `encl_op_array` indexed by `enum encl_op_type`.

## Control flow
`encl_body` treats `rdi` as an `encl_op_header`, validates the operation type, computes the handler address relative to `__encl_base`, and invokes the selected handler. Handlers copy values, execute ENCLU instructions, or populate the TCS page fields needed by dynamic TCS tests.

## Dependencies
The file is built freestanding with no libc, so it provides local `memcpy` and `memset`. It depends on `defines.h`, the linker-provided hidden `__encl_base`, and the bootstrap assembly passing the host operation pointer into `encl_body`.

## Integration points
Host tests in `main.c` create the operation records defined in `defines.h` and observe results through shared memory after `EEXIT`. `test_encl_bootstrap.S` provides the entry path and stack/SSA/TCS layout that calls `encl_body`.

## Risks
Operation dispatch relies on enum order matching `defines.h`. Incorrect relative address calculation would jump outside the enclave image. The local memory helpers are deliberately minimal and must remain sufficient for freestanding enclave use.

## Test/build signals
Build signal is successful freestanding link into `test_encl.elf`. Runtime signals are successful buffer round trips, address reads/writes, EACCEPT return codes, EMODPE permission recovery, and dynamic TCS creation tests.
