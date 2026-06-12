# Research: sources/linux/include/uapi/linux/memfd.h

## Purpose
This header defines memfd_create flags, sealing bits, hugepage selectors, and executable/write policy flags for anonymous file descriptors. The leading source comment describes: flags for memfd_create(2) (unsigned int).

## Important APIs/Data Structures
The header exports 19 object-like macros and 0 function-like helper macros; dominant macro families are `MFD_HUGE` (14), `MFD_ALLOW` (1), `MFD_CLOEXEC` (1), `MFD_EXEC` (1), `MFD_HUGETLB` (1), `MFD_NOEXEC` (1). Representative macros: `MFD_CLOEXEC` = `0x0001U`, `MFD_ALLOW_SEALING` = `0x0002U`, `MFD_HUGETLB` = `0x0004U`, `MFD_NOEXEC_SEAL` = `0x0008U`, `MFD_EXEC` = `0x0010U`, `MFD_HUGE_SHIFT` = `HUGETLB_FLAG_ENCODE_SHIFT`, `MFD_HUGE_MASK` = `HUGETLB_FLAG_ENCODE_MASK`, `MFD_HUGE_64KB` = `HUGETLB_FLAG_ENCODE_64KB`, `MFD_HUGE_512KB` = `HUGETLB_FLAG_ENCODE_512KB`, `MFD_HUGE_1MB` = `HUGETLB_FLAG_ENCODE_1MB`, plus 2 more.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<asm-generic/hugetlb_encode.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include libc syscall wrappers, memory-management selftests, runtime libraries, and kernel syscall implementations that validate these flag masks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Many values are consumed directly by syscalls, so accepting unknown bits, changing numeric values, or conflating internal-only and user flags can create ABI regressions. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include syscall wrapper builds and selftests that reject unknown flags while accepting the exported combinations. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/memfd.h_research.md`; no checklist state is modified.
