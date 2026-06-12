# Research: sources/linux/arch/sparc/lib/ashldi3.S

## Purpose
Compiler-emitted 64-bit arithmetic left-shift helper.

## Important APIs/Data Structures
- Visible entry points: `__ashldi3`
- The operand convention is the classic split 64-bit form in `%o0/%o1` and `%o2/%o3` for SPARC libgcc helpers.

## Control Flow
The helper first checks for a zero shift count, then distinguishes shifts smaller than 32 bits from shifts that cross the 32-bit word boundary. It recombines the two 32-bit halves into the correct shifted result and returns the updated high/low words.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`. `divdi3.S` additionally relies on other compiler-runtime conventions such as `__clz_tab` and the SPARC multiply-step instructions. Build-visible context: `lib-$(CONFIG_SPARC32) += lshrdi3.o ashldi3.o`

## Integration Points
These helpers exist because compiler-generated code can reference libgcc-style long-long operations even inside the kernel or low-level runtime.

## Risks
These files are easy to overlook during normal kernel work, but any register or carry bug will surface as silent arithmetic corruption in unrelated callers.

## Test/Build Signals
The source is 38 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
