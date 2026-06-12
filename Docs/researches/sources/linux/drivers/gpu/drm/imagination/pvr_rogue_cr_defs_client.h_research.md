# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_cr_defs_client.h

## Purpose
This header defines a client-visible subset of Rogue GPU control register addresses and bit fields used to program render setup state. It is a register contract rather than executable logic: consumers use the constants to construct values for TE, PPP, and ISP registers in command streams or firmware-visible command structures.

## Important APIs/Data Structures
- `ROGUE_CR_TE_AA` and its `X2`, `X`, `Y`, and `Y2` bit definitions describe tile engine anti-aliasing control bits.
- `ROGUE_CR_TE_MTILE1` and `ROGUE_CR_TE_MTILE2` provide macro tile X/Y field shifts and clear masks.
- `ROGUE_CR_TE_SCREEN` defines screen tile limits through `XMAX` and `YMAX`.
- `ROGUE_CR_PPP_SCREEN` defines pixel-space screen maximum fields.
- `ROGUE_CR_ISP_MTILE_SIZE` defines ISP macro tile size fields and alignment metadata.

## Control Flow
There is no runtime control flow. The file is consumed at compile time when driver code or generated command layouts need the numeric register offsets and bit encodings. The effective flow is value construction: select a register address, clear a field with `*_CLRMSK`, shift the input value with `*_SHIFT`, and write the resulting command/register value.

## Dependencies
The header has only include guards and constant definitions. It does not include Linux headers or other Rogue headers directly, so all type context and register access helpers must come from the including file.

## Integration Points
The constants align with firmware/client command payloads that carry TE/PPP/ISP state, especially render target and screen setup state in the Rogue firmware interface headers. These definitions are the bridge between higher-level render command fields and hardware register encodings.

## Risks
- Register definitions are hardware ABI values; changing any offset, mask, or shift can silently program invalid hardware state.
- Some masks are 32-bit-looking values while register masks are declared as 64-bit `MASKFULL`; callers need to preserve the intended value width.
- The file has no local static assertions, so mistakes are only caught when consumers exercise the affected register programming path or by hardware validation.

## Test/Build Signals
- A normal kernel build checks syntax and macro availability.
- Meaningful validation requires command stream or firmware command tests that program multi-sample, screen, macro tile, and ISP tile-size fields and compare expected register writes.
- Hardware bring-up or trace output is the strongest signal because these constants directly affect GPU register programming.
