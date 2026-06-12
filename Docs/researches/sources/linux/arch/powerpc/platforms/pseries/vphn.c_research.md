# Research: sources/linux/arch/powerpc/platforms/pseries/vphn.c

## Purpose
Provides the pSeries VPHN associativity unpacking routine and, in kernel builds, the HCALL wrapper that fetches home-node associativity information from firmware.

## Important APIs/Data Structures
`vphn_unpack_associativity()` converts the mixed-width packed hypervisor format into the `ibm,associativity`-style `__be32` cell array. The kernel-only `hcall_vphn()` issues `H_HOME_NODE_ASSOCIATIVITY` and invokes the unpacker on success. The code relies on constants from `asm/vphn.h`, including register count and buffer size.

## Control Flow
The unpacker first byte-swaps the raw `plpar_hcall9()` return registers into a big-endian array, then iterates 16-bit fields until a terminator (`0xffff`) or buffer limit. Fields with the top bit set become 15-bit values; fields without it are paired with the next 16-bit cell to form 32-bit domains. The first output cell is written with the resulting domain count. `hcall_vphn()` is a thin fetch-and-decode wrapper.

## Dependencies
Depends on PowerPC byte-order helpers and VPHN constants, plus `plpar_hcall9()`/HCALL definitions when built in-kernel. The file is intentionally dual-use and is also included by a userspace selftest.

## Integration Points
Consumed by pSeries NUMA/associativity callers such as VAS domain selection and by selftests that want to validate the unpacking logic without a kernel build.

## Risks
This is ABI-decoding code; incorrect endianness handling or off-by-one indexing would silently corrupt domain IDs. Because the same source is reused by a selftest, kernel-only additions must stay behind `#ifdef __KERNEL__`.

## Test/Build Signals
The in-file note about selftest inclusion is the main build signal: the source must compile both in-kernel and in userspace. Runtime validation is successful HCALL decoding into sensible associativity arrays and correct first-cell length values.
