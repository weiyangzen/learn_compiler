# Research: sources/linux/arch/arm/include/asm/krait-l2-accessors.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for krait l2 accessors.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `krait_set_l2_indirect_reg`, `krait_get_l2_indirect_reg`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASMARM_KRAIT_L2_ACCESSORS_H`.
- Extern symbols referenced or declared here include `krait_set_l2_indirect_reg`, `krait_get_l2_indirect_reg`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `krait_set_l2_indirect_reg`, `krait_get_l2_indirect_reg` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `krait_set_l2_indirect_reg`, `krait_get_l2_indirect_reg`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASMARM_KRAIT_L2_ACCESSORS_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
