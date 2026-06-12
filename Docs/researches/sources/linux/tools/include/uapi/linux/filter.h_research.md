# Research: sources/linux/tools/include/uapi/linux/filter.h

## Purpose

`filter.h` defines Linux socket filter data structures and classic BPF helper constants used with socket options such as `SO_ATTACH_FILTER` and TUN/TAP filter ioctls.

## Important APIs and Data Structures

`struct sock_filter` is a four-field classic BPF instruction containing `code`, true/false jump offsets, and `k`. `struct sock_fprog` packages an instruction count and pointer to the filter array. Helper macros `BPF_STMT()` and `BPF_JUMP()` build instruction initializers. The header also defines `BPF_MAJOR_VERSION`, `BPF_MINOR_VERSION`, `BPF_RVAL()`, `BPF_MISCOP()`, `BPF_MEMWORDS`, and ancillary negative offsets such as `SKF_AD_PROTOCOL`, `SKF_AD_IFINDEX`, and `SKF_AD_VLAN_TAG`.

## Control Flow

Consumers build an array of `sock_filter` instructions and pass a `sock_fprog` to kernel attachment APIs. At execution time the kernel interpreter/JIT uses opcode fields from `bpf_common.h` and may resolve ancillary offsets to packet metadata.

## Dependencies

The header includes `<linux/types.h>` and `<linux/bpf_common.h>`. TUN/TAP includes it for filter attachment structures.

## Integration Points

It is the classic BPF bridge between userspace packet filters, socket options, and device APIs that accept filter programs.

## Risks

The `filter` pointer in `sock_fprog` is a userspace pointer in UAPI context and must be copied safely by kernel code. Negative ancillary offsets are Linux-specific extensions; portable BPF tooling must account for them.

## Test and Build Signals

Signals include compiling classic BPF programs, attaching them to sockets or TUN/TAP devices, validating instruction counts against `BPF_MAXINSNS`, and checking ancillary metadata reads in packet filter tests.
