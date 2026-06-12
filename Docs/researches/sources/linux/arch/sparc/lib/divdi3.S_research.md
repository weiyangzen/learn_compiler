# Research: sources/linux/arch/sparc/lib/divdi3.S

## Purpose
Compiler-emitted signed 64-bit division helper derived from libgcc.

## Important APIs/Data Structures
- Visible entry points: `__divdi3`
- The operand convention is the classic split 64-bit form in `%o0/%o1` and `%o2/%o3` for SPARC libgcc helpers.

## Control Flow
The function normalizes the signs of dividend and divisor, separates a few easy divisor-width cases, uses shift/subtract long-division style loops to derive quotient digits, and then reapplies the sign at the end. The long middle section is straight out of libgcc-style multiword division code and includes careful carry and delay-slot sequencing.

## Dependencies
Dependencies are `linux/export.h`. `divdi3.S` additionally relies on other compiler-runtime conventions such as `__clz_tab` and the SPARC multiply-step instructions. Build-visible context: `lib-$(CONFIG_SPARC32) += divdi3.o udivdi3.o`

## Integration Points
These helpers exist because compiler-generated code can reference libgcc-style long-long operations even inside the kernel or low-level runtime.

## Risks
These files are easy to overlook during normal kernel work, but any register or carry bug will surface as silent arithmetic corruption in unrelated callers.

## Test/Build Signals
The source is 271 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
