# Research: sources/linux/arch/s390/include/asm/itcw.h

## Purpose
Declares the incremental builder API for FCX-enabled transport command words and related channel-I/O control blocks.

## Important APIs/data structures
Important functions are `itcw_calc_size()`, `itcw_init()`, `itcw_add_dcw()`, `itcw_add_tidaw()`, `itcw_set_data()`, `itcw_finalize()`, and `itcw_get_tcw()`. The opaque `struct itcw` hides construction state.

## Control flow
The intended flow is explicit: compute required buffer size, initialize an `itcw` builder in caller-provided memory, append DCWs and optional TIDAWs or direct data, then finalize and extract the finished `struct tcw`.

## Dependencies
Depends on FCX/channel-I/O data structures from `asm/fcx.h` and generic Linux scalar types.

## Integration points
Used by high-performance channel-I/O code that emits TCWs rather than classic CCWs. The API shape suggests a staged builder that keeps encoding details out of device drivers.

## Risks
Because the builder works inside caller-supplied storage, size calculation and append ordering must match exactly. Misuse can yield malformed transport command words that only fail at device-execution time.

## Test/build signals
Build-time signals are limited to type correctness. Runtime validation comes from FCX-enabled I/O paths successfully issuing reads, writes, and interrupt-related descriptors.
