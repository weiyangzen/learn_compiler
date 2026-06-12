# Research: sources/linux/arch/arm/mach-omap2/cm-regbits-7xx.h

## Purpose
This auto-generated header defines DRA7xx CM static-dependency bit positions. It is the low-level companion to DRA7xx clockdomain topology data.

## Important APIs/Data Structures
The file consists of `DRA7XX_*_STATDEP_SHIFT` macros, including domains such as `DSP1`, `DSP2`, `IPU1`, `IPU2`, `GPU`, `PCIE`, `ATL`, and `WKUPAON`. There are no functions or structs.

## Control Flow
No executable flow exists. Consumers copy the shift constants into `struct clockdomain.dep_bit` or use them to interpret CM dependency registers.

## Dependencies
The header is standalone and is primarily included by `clockdomains7xx_data.c` and other DRA7xx PRCM code.

## Integration Points
`clockdomains7xx_data.c` directly maps these shift constants into `dep_bit` fields for clockdomain objects. Correct integration depends on the values matching DRA7xx `CM_STATICDEP` register layout defined by the hardware manuals and PRCM partition headers.

## Risks
Because the file only defines shifts, errors are easy to miss during code review but can destabilize clockdomain dependency management at runtime. A single incorrect shift can cause unrelated domains to appear dependent.

## Test/Build Signals
There are no file-local tests. The immediate build signal is successful compilation of DRA7xx clockdomain code. Runtime confidence comes from correct DRA7xx dependency programming and successful idle/suspend behavior.
