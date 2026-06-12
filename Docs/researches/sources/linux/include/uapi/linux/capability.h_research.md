# Research: sources/linux/include/uapi/linux/capability.h

## Purpose
This header defines Linux capability UAPI constants, versioned capability data formats, and capability numbers used by user space to query and set process privilege bits.

## Important APIs/data structures
It defines the magic versions `_LINUX_CAPABILITY_VERSION_1`, `_2`, and `_3`, their UAPI aliases, and version-specific word counts. `struct __user_cap_header_struct` carries version and target pid; `struct __user_cap_data_struct` carries effective, permitted, and inheritable bitsets. Capability constants run from `CAP_CHOWN` through newer split privileges such as `CAP_BPF`, `CAP_PERFMON`, and `CAP_CHECKPOINT_RESTORE`, with `CAP_LAST_CAP` marking the highest known capability. Helper macros include `CAP_TO_INDEX` and `CAP_TO_MASK`.

## Control flow
User space passes the header and data arrays to `capget`/`capset`. The kernel interprets the version to determine array size and reads or updates capability sets. Code can map a capability number to a 32-bit word and bit mask with the helper macros.

## Dependencies
The header uses Linux UAPI integer types and syscall contracts but does not include a dependency in the viewed section. It is often included by libc capability wrappers and kernel headers.

## Integration points
The ABI underlies libcap, container runtimes, init systems, sandboxing tools, and kernel permission checks. Capability constants are also used in documentation, security policies, and file capability xattrs.

## Risks
Capability numbers are security ABI and cannot be renumbered. User space must handle kernels with a lower `CAP_LAST_CAP` and avoid assuming newer split capabilities are present. Version 1 has fewer words than modern versions, so callers should use version 3 for full coverage.

## Test/build signals
Build checks include compiling libcap-style users on 32-bit and 64-bit systems. Runtime tests should call `capget`, verify bit index/mask calculation, and exercise privilege-gated operations in namespaces and with file capabilities.
