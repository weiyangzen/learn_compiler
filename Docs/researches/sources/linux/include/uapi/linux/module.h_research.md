# Research: sources/linux/include/uapi/linux/module.h

## Purpose
This header defines init_module/finit_module flags that control module loading behavior such as version magic, symbol version, and compression handling. The leading source comment describes: Flags for sys_finit_module:.

## Important APIs/Data Structures
The header exports 3 object-like macros and 0 function-like helper macros; dominant macro families are `MODULE_INIT` (3). Representative macros: `MODULE_INIT_IGNORE_MODVERSIONS` = `1`, `MODULE_INIT_IGNORE_VERMAGIC` = `2`, `MODULE_INIT_COMPRESSED_FILE` = `4`.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include module loading/signing tools, kmod/libkmod, and kernel module loader code that parse these flags or signature trailers. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
The module loader treats these values as security and compatibility controls; parsing drift can reject valid modules or weaken signature policy. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include syscall wrapper builds and selftests that reject unknown flags while accepting the exported combinations. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/module.h_research.md`; no checklist state is modified.
