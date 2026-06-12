# Research: sources/linux/arch/powerpc/include/asm/linkage.h

## Purpose
Defines a couple of PowerPC64 ELFv1-specific symbol aliasing helpers used around syscall and ABI linkage. The header is intentionally narrow and only activates for one ABI variant.

## Important APIs/Data Structures
Important macros are `cond_syscall(x)` and `SYSCALL_ALIAS(alias, name)`. Under `CONFIG_PPC64_ELF_ABI_V1`, they emit assembler directives that create weak syscall aliases and the dotted function-descriptor form expected by the ABI.

## Control Flow
Control flow is all at assembly/link time. Sources expand these macros to create alias symbols that later participate in normal syscall dispatch or exported symbol resolution.

## Dependencies
Dependencies are the PowerPC64 ELFv1 ABI and `asm/types.h`. The macros assume the target toolchain understands the `.weak`, `.set`, and dotted-symbol conventions used by old ppc64 ABIs.

## Integration Points
Integration points are syscall definition sites and any code that must provide ABI-compatible alternate symbol names on ppc64 ELFv1 builds.

## Risks
The risk is ABI-specific breakage. Accidentally using these helpers outside the intended ABI, or changing symbol naming conventions without adjusting both dotted and non-dotted aliases, can create subtle link or runtime dispatch failures.

## Test/Build Signals
Build signals should include at least one `CONFIG_PPC64_ELF_ABI_V1` build to ensure assembler acceptance and symbol generation. Runtime signals are mostly indirect: successful syscall resolution and symbol exports on ABI-v1 kernels.
