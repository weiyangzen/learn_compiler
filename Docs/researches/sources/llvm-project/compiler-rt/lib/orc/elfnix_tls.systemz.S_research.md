# Research: sources/llvm-project/compiler-rt/lib/orc/elfnix_tls.systemz.S

## Purpose

`elfnix_tls.systemz.S` implements the SystemZ/s390x-specific ORC TLS offset helper. SystemZ uses `__tls_get_offset` semantics, so the stub returns an offset from the thread descriptor rather than a direct TLS address.

## Important APIs and Data Structures

The exported symbol is `___orc_rt_elfnix_tls_get_offset` on `__s390x__`. It calls `__orc_rt_elfnix_tls_get_addr_impl` and converts the resulting address to a thread-pointer-relative offset.

## Control Flow

The function saves registers, allocates a stack frame, computes the TLS index pointer from the GOT offset in `%r2` and `%r12`, calls the common C++ address helper, reads the thread descriptor through access registers, subtracts it from the returned address, restores registers, and returns the offset in `%r2`.

## Dependencies

The file depends on s390x assembly syntax, SystemZ TLS ABI details, access-register thread-pointer reads, and the ELFNix C++ TLS helper.

## Integration Points

It connects JITed SystemZ ELF TLS access sequences to ORC's per-thread TLS storage while matching the platform's offset-returning ABI.

## Risks

The ABI differences are subtle: passing a GOT offset instead of a direct index and returning an offset are both required. Incorrect frame offsets or thread-pointer reconstruction would produce invalid TLS addresses. The file is active only for `__s390x__`.

## Test and Build Signals

Build signals are successful s390x assembly. Runtime signals include correct offsets from the thread descriptor and correct TLS values when JITed code applies those offsets.
