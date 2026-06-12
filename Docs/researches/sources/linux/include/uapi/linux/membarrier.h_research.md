# Research: sources/linux/include/uapi/linux/membarrier.h

## Purpose
This header defines membarrier syscall command and registration flags used by user space to request memory-ordering barriers across threads or expedited domains. The leading source comment describes: linux/membarrier.h membarrier system call API Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, in.

## Important APIs/Data Structures
Named enums include `membarrier_cmd`, `membarrier_cmd_flag`. The header exports 0 object-like macros and 0 function-like helper macros; dominant macro families are none.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include libc syscall wrappers, memory-management selftests, runtime libraries, and kernel syscall implementations that validate these flag masks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Many values are consumed directly by syscalls, so accepting unknown bits, changing numeric values, or conflating internal-only and user flags can create ABI regressions. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include syscall wrapper builds and selftests that reject unknown flags while accepting the exported combinations. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/membarrier.h_research.md`; no checklist state is modified.
