# Research: sources/linux/tools/testing/selftests/sgx/test_encl_bootstrap.S

## Purpose
This assembly file defines the static enclave TCS pages, SSA pages, stacks, and entry code that transfers control to the C enclave body and exits with EEXIT.

## Important APIs/data structures
- Defines an `ENCLU` macro emitting the ENCLU opcode.
- Creates a `.tcs` section with two TCS pages pointing to `encl_entry`.
- Defines `encl_entry`, `encl_dyn_entry`, and `encl_entry_core`.
- Allocates `encl_ssa_tcs1`, `encl_ssa_tcs2`, and separate stacks in `.data`.

## Control flow
On entry, `encl_entry` derives the correct stack from the TCS base in `rbx`, swaps to the enclave stack, saves the host return address after EENTER, calls `encl_body`, restores the host stack, loads the EEXIT target into `rbx`, and executes ENCLU EEXIT. `encl_dyn_entry` supports dynamically created TCS pages by deriving the stack from the page before the TCS.

## Dependencies
The file depends on x86 SGX entry register conventions, the linker script placing sections and symbols predictably, and `encl_body` being available from `test_encl.c`.

## Integration points
`load.c` treats the first RW load segment as TCS. `main.c` enters TCS #1 and TCS #2 by setting `run.tcs` to enclave base and base plus one page, and dynamic TCS tests use `encl_dyn_entry`.

## Risks
TCS field offsets, SSA addresses, and stack calculations are architectural ABI details. Any linker layout or section ordering change can break enclave entry or dynamic TCS assumptions.

## Test/build signals
Build signal is successful inclusion in `test_encl.elf`. Runtime signals are passing `tcs_entry`, normal `EEXIT` reporting, and dynamic TCS workload execution in `tcs_create`.
