# Research: sources/linux/tools/lib/bpf/usdt.bpf.h

## Purpose
Provides the BPF-side helper library for libbpf USDT programs, including maps, argument decoding helpers, cookie retrieval, and the `BPF_USDT` convenience macro.

## Important APIs/Data Structures
Defines `enum __bpf_usdt_arg_type`, `struct __bpf_usdt_arg_spec`, and `struct __bpf_usdt_spec`, which must match `usdt.c`. Declares weak maps `__bpf_usdt_specs` and `__bpf_usdt_ip_to_spec_id`. Public helper-style functions are `bpf_usdt_arg_cnt`, `bpf_usdt_arg_size`, `bpf_usdt_arg`, and `bpf_usdt_cookie`. `BPF_USDT` expands typed handler wrappers.

## Control Flow
At runtime, `__bpf_usdt_spec_id` gets the spec ID from BPF attach cookie when available, otherwise by looking up current IP in the IP-to-spec map. Argument helpers fetch the spec from the array map, bounds-check the requested argument, then interpret it as a constant, register value, register dereference, or SIB-addressed dereference. Values are sign- or zero-extended according to the parsed byte size.

## Dependencies
Uses BPF helper headers, `struct pt_regs`, `bpf_probe_read_kernel`, `bpf_probe_read_user`, map definitions, kconfig extern `LINUX_HAS_BPF_COOKIE`, and byte-order-specific layout.

## Integration Points
Included by user BPF programs that attach via libbpf USDT support in `usdt.c`. The user-space manager populates the maps this header reads.

## Risks
Struct layout compatibility with `usdt.c` is critical. Unsupported argument modes, wrong `pt_regs` offsets, endianness shifts, missing cookies, and map capacity mismatches surface as runtime read failures or zero cookies.

## Test/Build Signals
BPF compile tests should include `BPF_USDT` handlers and all argument counts up to 12. Runtime tests need cookie and no-cookie kernels, constants/registers/dereferences/SIB, signed and unsigned 1/2/4/8-byte args, and invalid arg bounds.
