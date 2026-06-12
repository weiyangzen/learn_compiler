# Research: sources/linux/arch/arm/mach-omap2/cm-regbits-44xx.h

## Purpose
This auto-generated header defines OMAP44xx CM bitfields for module mode, idle-state decoding, clockdomain transition control, and static dependency bits between major clockdomains.

## Important APIs/Data Structures
The API is a compact set of macros. Key definitions include `OMAP4430_IDLEST_MASK`, `OMAP4430_MODULEMODE_MASK`, `OMAP4430_CLKTRCTRL_MASK`, and dependency shifts such as `OMAP4430_MEMIF_STATDEP_SHIFT` and `OMAP4430_L4WKUP_STATDEP_SHIFT`.

## Control Flow
There is no local control flow. Callers use these values to interpret `CM_*_CLKCTRL` and `CM_STATICDEP` registers and to construct register writes.

## Dependencies
The header is intended for OMAP4 CM implementation files such as `cminst44xx.c` and for data files that assign dependency bits, such as OMAP4-family clockdomain descriptions.

## Integration Points
`cminst44xx.c` relies on the module mode and idle-state semantics, while clockdomain data files rely on the `STATDEP` shift values to set `dep_bit`. The definitions therefore bridge register programming and topology description.

## Risks
A wrong `STATDEP` shift can corrupt clockdomain dependency management even if module-mode handling remains correct. The file is generated, so direct edits can be fragile and may not survive regeneration.

## Test/Build Signals
There are no tests here. Build confidence comes from successful compilation of OMAP4 CM and clockdomain code. Runtime confidence comes from working OMAP4 idle transitions and dependency handling.
