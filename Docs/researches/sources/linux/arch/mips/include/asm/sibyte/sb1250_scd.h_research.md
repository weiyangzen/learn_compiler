# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_scd.h

## Purpose
This header is the register-field catalog for the Sibyte/Broadcom SB1250 system control and debug block. It exists so low-level platform code can name bit positions in the revision, manufacturing, and system configuration registers instead of hard-coding shifts and masks.

## Important APIs/Data Structures
The file is entirely macro-driven and builds on `<asm/sibyte/sb1250_defs.h>` helpers such as `_SB_MAKEMASK`, `_SB_MAKEVALUE`, and `_SB_GETVALUE`. Important macro families describe system revision decoding (`S_SYS_REVISION`, `G_SYS_REVISION`, `K_SYS_REVISION_*`), cache-size and CPU-count extraction, SoC part and peripheral-set decoding, manufacturing register fields, and system configuration fields. `SYS_SOC_TYPE` is the most behavioral macro: it normalizes alternate BCM1250 encodings back to the canonical SoC type, with both C and assembler forms.

## Control Flow
There is no runtime control flow in the C sense, but the header does encode decision logic through preprocessor and macro expansion. Feature gates such as `SIBYTE_HDR_FEATURE_CHIP(1250)` and `SIBYTE_HDR_FEATURE_1250_112x` decide which revision aliases and register fields are visible. The assembler version of `SYS_SOC_TYPE` emits branches that collapse alternate revision encodings, while the C version uses a ternary expression for the same normalization.

## Dependencies
The header depends directly on `<asm/sibyte/sb1250_defs.h>` for all bitfield-construction primitives and on the `SIBYTE_HDR_FEATURE*` configuration macros defined by that support layer. It assumes consumers are reading hardware registers whose layout matches the cited SB1250/BCM112x/BCM1480 specifications.

## Integration Points
Any MIPS Sibyte code that reads SCD registers can include this header to decode chip stepping, cache size, core count, wafer/manufacturing information, or PLL/system configuration settings. The availability of both assembler-safe and C-safe forms shows it is meant to be shared by early boot assembly, board support code, and runtime drivers that need chip identification.

## Risks
The file is high-risk to change because many constants are hardware ABI. Several comments explicitly discourage use of older aliases such as `K_SYS_REVISION_PASS*` and `K_SYS_PART_*`, which suggests a compatibility burden with older code. A wrong shift, mask, or alternate-SoC normalization would silently misidentify silicon revisions and could cascade into board-specific workarounds or cache sizing mistakes.

## Test/Build Signals
Build signal: successful preprocessing for the selected Sibyte chip family and successful assembly/C compilation of users that consume the macros. Runtime confidence comes from correct chip-revision detection, coherent cache-size reporting, and correct selection of chip-specific workarounds on SB1250/BCM112x/BCM1480 systems.
