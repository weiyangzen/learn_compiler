# Research: sources/linux/include/uapi/linux/filter.h

## Purpose
This header defines classic socket filter UAPI structures and helper macros for BPF programs attached to sockets.

## Important APIs/Data Structures
`struct sock_filter` is one classic BPF instruction with opcode, jump offsets, and constant field. `struct sock_fprog` passes an instruction array and length to socket options such as `SO_ATTACH_FILTER`. Macros include BPF version constants, `BPF_STMT`, `BPF_JUMP`, accumulator return helpers, misc op selectors, scratch memory count, and Linux ancillary data offsets such as `SKF_AD_PROTOCOL`, `SKF_AD_IFINDEX`, `SKF_AD_MARK`, and VLAN fields.

## Control Flow
The header encodes instruction stream construction rather than C control flow. Userspace builds a filter program, passes it to the kernel, and the classic BPF interpreter/JIT executes it against packets and ancillary metadata.

## Dependencies
It includes `linux/compiler.h`, `linux/types.h`, and `linux/bpf_common.h`.

## Integration Points
It integrates with socket filtering, packet capture tools, seccomp heritage concepts, tcpdump/libpcap classic BPF emitters, and kernel cBPF-to-eBPF translation paths.

## Risks
Negative offsets are special Linux ancillary references and must not be treated as packet offsets. Program length and pointer fields require validation. Classic BPF opcode compatibility with BSD is intentional, so value changes would break filter compilers.

## Test/Build Signals
Build tests include cBPF program construction. Runtime tests should attach filters, verify packet acceptance/rejection, decode ancillary loads, and exercise invalid program rejection.
