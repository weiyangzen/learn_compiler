# Research: sources/linux/arch/hexagon/include/uapi/asm/unistd.h

## Purpose
This header supplies the Hexagon syscall-number UAPI and documents that the kernel reuses it for three distinct phases: normal syscall number export, syscall prototype generation, and syscall table initialization. It also patches the naming around `sync_file_range` for the architecture-specific ABI.

## Important APIs/Data Structures
The file includes `<asm/unistd_32.h>` for the bulk syscall list, defines `__NR_sync_file_range2` as syscall number `84`, and undefines `__NR_sync_file_range`. The comment is important because it explains why the same header must be safe both for plain inclusion and for macro-driven table generation.

## Control Flow
There is no runtime flow, but there is important preprocessor flow: the same macro-expanded source is consumed differently depending on whether `__SYSCALL` is defined by the includer. That design feeds directly into `kernel/syscalltab.c`.

## Dependencies
It depends on `<asm/unistd_32.h>` for the authoritative syscall list and on external includers defining `__SYSCALL` in specific ways when generating declarations or table entries. The special-case rename for `sync_file_range` must stay aligned with the syscall table aliases in kernel code.

## Integration Points
`kernel/syscalltab.c` is the explicit integration point named in the comments, and signal restart logic in `kernel/signal.c` depends on stable syscall numbering semantics. User space also consumes the exported `__NR_*` constants through the installed UAPI headers.

## Risks
Syscall-number drift is ABI-breaking and can silently redirect user-space calls to the wrong handlers. The local override of `sync_file_range` is also fragile because it depends on parallel aliasing in the syscall table source.

## Test/Build Signals
Build signals come from successful preprocessing of `kernel/syscalltab.c` and any generated syscall declarations. Runtime regressions would show up as incorrect syscall dispatch, especially for `sync_file_range` compatibility behavior.
