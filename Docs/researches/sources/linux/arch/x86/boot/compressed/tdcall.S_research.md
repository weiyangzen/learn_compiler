# Research: sources/linux/arch/x86/boot/compressed/tdcall.S

## Purpose
Thin assembly wrapper that pulls the shared TDX `tdcall` implementation into the compressed-kernel build.

## Important APIs/Data Structures
- The file contains only `#include "../../coco/tdx/tdcall.S"`, so all callable symbols come from the included shared source rather than local code.

## Control Flow
There is no local logic. During assembly, the shared TDX source is textually included so the compressed boot image gets the same low-level TD call implementation as the wider CoCo code.

## Dependencies
Depends entirely on the included `coco/tdx/tdcall.S` file, which is outside the listed subset and therefore not directly inspectable here.

## Integration Points
Lets compressed-boot TDX helpers such as `tdx.c` resolve `__tdx_hypercall`-style entry points without duplicating the assembly in two trees.

## Risks
Because the real implementation is outside this subset, this wrapper alone says nothing about calling convention, clobbers, or failure handling beyond the fact that the code is shared. Any change in the included file directly changes compressed-boot behavior.

## Test/Build Signals
Build signal is successful preprocessing and assembly with the shared TDX source found. Runtime signal is indirect through higher-level TDX hypercall users working during early boot.
