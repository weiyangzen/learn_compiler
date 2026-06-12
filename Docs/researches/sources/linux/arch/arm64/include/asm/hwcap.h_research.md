# Research: sources/linux/arch/arm64/include/asm/hwcap.h

## Purpose
Defines the arm64 and compat userspace HWCAP bit namespaces and maps them to the kernel's internal feature-numbering scheme.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_HWCAP_H`, `COMPAT_HWCAP_SWP`, `COMPAT_HWCAP_HALF`, `COMPAT_HWCAP_THUMB`, `COMPAT_HWCAP_26BIT`, `COMPAT_HWCAP_FAST_MULT`, `COMPAT_HWCAP_FPA`, `COMPAT_HWCAP_VFP`, `COMPAT_HWCAP_EDSP`, `COMPAT_HWCAP_JAVA`, ....

## Control Flow
The important behavior is numbering and translation: kernel code uses `cpu_have_named_feature()`, while userspace sees `ELF_HWCAP{,2,3}` bitfields derived from sanitized feature state.

## Dependencies
- Direct header dependencies: `<uapi/asm/hwcap.h>`, `<asm/cpufeature.h>`, `<linux/log2.h>`, `"asm/kernel-hwcap.h"`.
- Configuration gates visible in this file: `CONFIG_COMPAT`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Links cpufeature state to ELF auxiliary vectors, compat processes, and internal feature tests.

## Risks
Userspace ABI exposure is sticky. A wrong HWCAP mapping can break feature detection in libraries and JITs for years.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_COMPAT`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
