# Research: sources/linux/include/uapi/linux/mman.h

## Purpose
This header defines Linux mmap, mprotect, msync, madvise, mlock, memory-populate, and process memory policy constants exported to libc and applications. The leading source comment describes: Share changes.

## Important APIs/Data Structures
Exported structs include `cachestat_range`, `cachestat`. The header exports 25 object-like macros and 0 function-like helper macros; dominant macro families are `MAP_HUGE` (15), `MAP_SHARED` (2), `MAP_DROPPABLE` (1), `MAP_PRIVATE` (1), `MREMAP_DONTUNMAP` (1), `MREMAP_FIXED` (1), `MREMAP_MAYMOVE` (1), `OVERCOMMIT_ALWAYS` (1). Representative macros: `MREMAP_MAYMOVE` = `1`, `MREMAP_FIXED` = `2`, `MREMAP_DONTUNMAP` = `4`, `OVERCOMMIT_GUESS` = `0`, `OVERCOMMIT_ALWAYS` = `1`, `OVERCOMMIT_NEVER` = `2`, `MAP_SHARED` = `0x01`, `MAP_PRIVATE` = `0x02`, `MAP_SHARED_VALIDATE` = `0x03`, `MAP_DROPPABLE` = `0x08`, plus 2 more.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<asm/mman.h>`, `<asm-generic/hugetlb_encode.h>`, `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include libc syscall wrappers, memory-management selftests, runtime libraries, and kernel syscall implementations that validate these flag masks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Many values are consumed directly by syscalls, so accepting unknown bits, changing numeric values, or conflating internal-only and user flags can create ABI regressions. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include syscall wrapper builds and selftests that reject unknown flags while accepting the exported combinations. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mman.h_research.md`; no checklist state is modified.
