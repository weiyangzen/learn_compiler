# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/thumb1/cmpdf2.S

## Purpose
Implements a soft-float double-precision three-way comparison helper and aliases related compiler-rt comparison entry points to it.

## Important APIs/Data Structures
Exports/aliases `__cmpdf2`, `__compiler_rt_softfp_cmpdf2`, `__eqdf2`, `__ledf2`, `__ltdf2`, `__nedf2`. The wrapper defines operand aliases and a return-result macro before including the shared compare skeleton.

## Control Flow
When hard-float PCS is active in the ARM variant, arguments are moved out of VFP registers and the internal softfp helper is called. The core comparison work is delegated to the included comparison skeleton, while the local `NaN` label supplies this helper's unordered return convention.

## Dependencies
Includes `../../assembly.h`, `../crt_endian.h`, `dcmp.h`. The file depends on `assembly.h`; double-precision variants also depend on endian register aliases from `crt_endian.h`.

## Integration Points
Compiler-generated calls to `__cmpdf2` and its aliases use this routine when software comparison is needed. NaN handling is intentionally tied to the ABI variant and returns positive for `cmp`/`le` style helpers.

## Risks
Risks include aliasing the correct helper names, preserving the GNU comparison convention except for the documented NaN result, and keeping VFP PCS wrapper register moves consistent with the softfp entry point.

## Test/Build Signals
Build signals are symbol aliases and successful assembly in ARM/Thumb modes. Runtime signals are comparison results for less/equal/greater, signed zeros, infinities, and NaNs for every alias.

## Source Notes
This report is based on the listed file only. The file has 62 source lines. Exported or macro-level symbols detected here: `__cmpdf2`, `__compiler_rt_softfp_cmpdf2`, `__eqdf2`, `__ledf2`, `__ltdf2`, `__nedf2`. Includes detected here: `../../assembly.h`, `../crt_endian.h`, `dcmp.h`.
