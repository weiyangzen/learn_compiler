# Research: sources/linux/include/linux/bpf_lirc.h

## Purpose
This header declares BPF attach, detach, and query operations for LIRC mode2 infrared programs.

## Important APIs and Data Structures
- Under `CONFIG_BPF_LIRC_MODE2`, `lirc_prog_attach()`, `lirc_prog_detach()`, and `lirc_prog_query()` connect BPF syscall attributes to LIRC program attachment state.
- Without that configuration, the same functions are inline stubs returning `-EINVAL`.
- The interface uses `union bpf_attr`, `struct bpf_prog`, and a userspace `union bpf_attr __user *` for query output.

## Control Flow
The BPF syscall attach path calls `lirc_prog_attach()` with parsed attributes and a loaded program. Detach removes the program described by attributes, and query reports current attachment state to userspace. In unsupported builds, attach, detach, and query fail immediately.

## Dependencies
The header includes UAPI BPF definitions and depends on `CONFIG_BPF_LIRC_MODE2` for active implementation symbols.

## Integration Points
It integrates the BPF syscall layer with the LIRC mode2 subsystem and the BPF program type list in `bpf_types.h`.

## Risks
Unsupported builds return `-EINVAL` rather than `-EOPNOTSUPP`, so callers and tests must match that historical behavior. Attribute validation is implementation-owned. Program type and target device compatibility must be enforced outside this header.

## Test/Build Signals
Build with and without `CONFIG_BPF_LIRC_MODE2`. Runtime signals include attach/detach/query tests for LIRC mode2 devices, invalid attribute rejection, unsupported-config error behavior, and clean device teardown with attached programs.
