# Research: sources/linux/arch/loongarch/include/asm/prefetch.h

## Purpose
Provides LoongArch prefetch op constants and assembly macros so low-level code can emit `preld` only when the CPU configuration advertises prefetch support.

## Important APIs/Data Structures
Notable macros/constants: `__ASM_PREFETCH_H`, `Pref_Load`, `Pref_Store`. Assembly labels/macros: `__pref`, `pref_load`, `pref_store`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `__pref`, `pref_load`, `pref_store`. Behavior changes materially under configuration guards such as `CONFIG_CPU_HAS_PREFETCH`.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax. Important configuration gates are `CONFIG_CPU_HAS_PREFETCH`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_CPU_HAS_PREFETCH`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
