# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-arm64-register-enums.h

## Purpose
This header defines LLDB internal register numbers for AArch64/ARM64. It supplies stable enum constants and group counts used by ARM64 register metadata and contexts.

## Important APIs/data structures
The anonymous enum in `lldb_private` covers 64-bit GPRs `x0`-`x28`, `fp`, `lr`, `sp`, `pc`, `cpsr`, 32-bit `w0`-`w28` aliases, vector/FPU registers `v0`-`v31`, `s0`-`s31`, `d0`-`d31`, `fpsr`, `fpcr`, exception registers, and debug breakpoint/watchpoint registers. Count constants derive from first/last GPR and FPR markers.

## Control flow
The file is pure enum definition. Sequential numbering encodes register order and alias groups; no functions or macros execute.

## Dependencies
It has no includes except its guard. Consumers include it to fill `RegisterInfo` LLDB register-kind fields and to build register sets.

## Integration points
ARM64 process plugins, native register contexts, and utility register tables use these constants for register lookup. Stop handling such as Mach ptrauth detection relies on ARM64 register contexts being able to find names like `x16`, though this header only provides the internal numbering.

## Risks
The enum does not include scalable SVE/SME registers; those are handled elsewhere. Reordering aliases or range markers would break table counts and cache invalidation in consumers. Multiple views of vector registers require alias-aware register context behavior.

## Test/build signals
Builds catch direct enum-name breakage. Functional signals include ARM64 register dump ordering, `x`/`w` alias coherency, vector register reads, exception register display, and debug register support.
