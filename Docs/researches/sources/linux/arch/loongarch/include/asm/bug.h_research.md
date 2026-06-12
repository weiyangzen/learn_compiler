# Research: sources/linux/arch/loongarch/include/asm/bug.h

## Purpose
Defines the LoongArch-side contract for BUG/WARN trap emission. The file comment highlights __asm_bug_h.

## Important APIs/Data Structures
- macros/constants: _BUGVERBOSE_LOCATION, __BUGVERBOSE_LOCATION, __BUG_ENTRY, ASM_BUG_FLAGS, ASM_BUG, __BUG_FLAGS, __WARN_FLAGS, BUG, HAVE_ARCH_BUG
- functions/hooks: instrumentation_begin, __BUG_FLAGS, instrumentation_end, unreachable

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as instrumentation_begin, __BUG_FLAGS, instrumentation_end, unreachable. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <asm/break.h>, <linux/stringify.h>, <linux/objtool.h>, <asm-generic/bug.h>
- configuration toggles referenced directly: CONFIG_DEBUG_BUGVERBOSE, CONFIG_GENERIC_BUG

## Integration Points
Integrated by kernel observability and debug features. Tracing, probes, breakpoints, and BUG/WARN handling all patch or interpret LoongArch instructions through this header.

## Risks
Instruction encodings and patch sites are architecture-specific. A small constant or field error can turn a legitimate patch or trap into invalid control flow.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
