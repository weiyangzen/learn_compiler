# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-fau.h

## Purpose
This header exposes the software interface to the Octeon Fetch-And-Add Unit. It provides synchronous and asynchronous atomic arithmetic and write operations against FAU registers in 8-, 16-, 32-, and 64-bit widths.

## Important APIs/Data Structures
- Address-building macros: `CVMX_FAU_LOAD_IO_ADDRESS` and the `CVMX_FAU_BITS_*` field definitions.
- Width enum: `cvmx_fau_op_size_t`.
- Tagwait return structs: `cvmx_fau_tagwait64_t`, `cvmx_fau_tagwait32_t`, `cvmx_fau_tagwait16_t`, and `cvmx_fau_tagwait8_t`.
- Async result union: `cvmx_fau_async_tagwait_result_t`.
- Internal helpers: `__cvmx_fau_store_address`, `__cvmx_fau_atomic_address`, and `__cvmx_fau_iobdma_data`.
- Public inline APIs: `cvmx_fau_fetch_and_add*`, `cvmx_fau_tagwait_fetch_and_add*`, `cvmx_fau_async_*`, `cvmx_fau_atomic_add*`, and `cvmx_fau_atomic_write*`.

## Control Flow
Each operation builds a special IO address encoding operation size, register number, tagwait/noadd bits, and increment value. Synchronous variants then issue typed reads or writes through `cvmx_read64_int*` / `cvmx_write64_int*`, while asynchronous variants package the request into an IOBDMA descriptor and submit it with `cvmx_send_single`.

## Dependencies
- Depends on the broader CVMX address and IO helper layer, including `cvmx_build_io_address`, `CVMX_ADD_IO_SEG`, typed IO accessors, and `cvmx_send_single`.
- Endianness influences the `SWIZZLE_*` definitions and result interpretation.
- FAU register numbering is shared with allocation policy in `cvmx-config.h`.

## Integration Points
- Lockless counters, queue accounting, and other shared-state fast paths use the synchronous fetch-and-add and write APIs.
- Asynchronous variants integrate with scratchpad-based completion handling where the caller later reads results from scratch memory.
- Tagwait APIs are relevant when ordering against tagged hardware activity matters.

## Risks
- Width mismatches between the chosen API and the allocated FAU register type can corrupt adjacent state.
- Scratchpad addresses for async operations must satisfy the hardware’s expected alignment and addressing rules.
- Tagwait return structs pack error and value together; callers must check the error bit rather than assuming a valid prior value.

## Test/Build Signals
- Build signal is successful inlining of the typed IO helper calls.
- Runtime validation includes atomic counter increment tests, async completion to scratchpad, and tagwait timeout/error handling on real hardware.
