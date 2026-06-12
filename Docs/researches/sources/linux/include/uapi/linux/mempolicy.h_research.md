# Research: sources/linux/include/uapi/linux/mempolicy.h

## Purpose
This header defines NUMA memory-policy modes and flags for set_mempolicy, get_mempolicy, mbind, migration, and zone-reclaim UAPI calls. The leading source comment describes: NUMA memory policies for Linux..

## Important APIs/Data Structures
Anonymous enum constants include `MPOL_DEFAULT`, `MPOL_PREFERRED`, `MPOL_BIND`, `MPOL_INTERLEAVE`, `MPOL_LOCAL`, `MPOL_PREFERRED_MANY`, `MPOL_WEIGHTED_INTERLEAVE`, `MPOL_MAX`. The header exports 20 object-like macros and 0 function-like helper macros; dominant macro families are `MPOL_F` (9), `MPOL_MF` (6), `MPOL_MODE` (1), `MPOL_USER` (1), `RECLAIM_UNMAP` (1), `RECLAIM_WRITE` (1), `RECLAIM_ZONE` (1). Representative macros: `MPOL_F_STATIC_NODES` = `(1 << 15)`, `MPOL_F_RELATIVE_NODES` = `(1 << 14)`, `MPOL_F_NUMA_BALANCING` = `(1 << 13)`, `MPOL_MODE_FLAGS` = `\`, `MPOL_USER_NODEMASK_FLAGS` = `(MPOL_F_STATIC_NODES | MPOL_F_RELATIVE_NODES)`, `MPOL_F_NODE` = `(1<<0)`, `MPOL_F_ADDR` = `(1<<1)`, `MPOL_F_MEMS_ALLOWED` = `(1<<2)`, `MPOL_MF_STRICT` = `(1<<0)`, `MPOL_MF_MOVE` = `(1<<1)`, plus 2 more.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<linux/errno.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include libc syscall wrappers, memory-management selftests, runtime libraries, and kernel syscall implementations that validate these flag masks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Many values are consumed directly by syscalls, so accepting unknown bits, changing numeric values, or conflating internal-only and user flags can create ABI regressions. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include syscall wrapper builds and selftests that reject unknown flags while accepting the exported combinations. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mempolicy.h_research.md`; no checklist state is modified.
