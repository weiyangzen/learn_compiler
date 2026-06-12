# Research: sources/linux/tools/lib/bpf/bpf_endian.h

## Purpose
This header provides endian conversion macros that work in both BPF program code and userspace code, using compiler byte-order definitions rather than libc byte-order headers.

## Important APIs/Data Structures
- Byte move/swap internals: `___bpf_mvb`, `___bpf_swab16`, `___bpf_swab32`, and `___bpf_swab64`.
- Internal conversion macros choose bswap or identity based on `__BYTE_ORDER__`.
- Public macros: `bpf_htons`, `bpf_ntohs`, `bpf_htonl`, `bpf_ntohl`, `bpf_cpu_to_be64`, and `bpf_be64_to_cpu`.
- Uses `__builtin_constant_p()` to select constant-expression swaps for literals.

## Control Flow
- At preprocessing time, the header selects little-endian or big-endian conversion definitions.
- At expression expansion time, each public macro selects a constant implementation or builtin runtime byteswap.

## Dependencies
- Requires compiler-defined `__BYTE_ORDER__`, `__ORDER_LITTLE_ENDIAN__`, and `__ORDER_BIG_ENDIAN__`.
- Uses Linux integer typedefs such as `__u16`, `__u32`, and `__u64`; callers generally get them through BPF headers.

## Integration Points
- Included by BPF programs and sometimes userspace support code needing consistent network-byte-order conversion.
- Avoids relying on libc headers because BPF target endianness is selected by the compiler target (`bpfel`/`bpfeb`).

## Risks
- Compilation fails intentionally if compiler byte order is unavailable or unexpected.
- The macros evaluate `x` within constant/nonconstant branches; callers should avoid expressions with side effects even though only one branch is selected by the conditional operator.
- Type assumptions depend on Linux-style `__u*` typedefs being available before use.

## Test/Build Signals
- Compile tests should target both `bpfel` and `bpfeb` when possible.
- Unit tests can verify constant and nonconstant conversions for 16-, 32-, and 64-bit values.
