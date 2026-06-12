# Research: sources/linux/include/soc/imx/cpu.h

## Purpose
Defines numeric CPU identifiers for NXP/Freescale i.MX and Vybrid SoCs and exposes the global detected CPU type for non-assembly code.

## Important APIs/Data Structures
Macros enumerate MX1, MX21, MX25, MX27, MX31, MX35, MX50, MX51, MX53, i.MX6 variants, i.MX7 variants, and Vybrid VF500/VF510/VF600/VF610 IDs. `__mxc_cpu_type` is declared for C code outside assembly.

## Control Flow
Platform identification code sets `__mxc_cpu_type`, and machine/driver code compares it against the macros to select SoC-specific behavior. The header itself contains no helper functions.

## Dependencies
No includes. The extern is hidden from assembly through `__ASSEMBLY__` guard.

## Integration Points
Used by i.MX platform and driver code that needs legacy numeric SoC identification outside device-tree matching.

## Risks
Numeric IDs are a legacy interface and can be confused with revision values from `revision.h`. The i.MX6ULZ ID is virtual, so it may not correspond directly to a hardware register value. Direct global comparisons can be less robust than compatible-based matching for new SoCs.

## Test/Build Signals
Build signals include C and assembly users compiling with the guard. Runtime signals include `__mxc_cpu_type` matching the booted SoC and SoC-specific branches selecting the intended code paths.
