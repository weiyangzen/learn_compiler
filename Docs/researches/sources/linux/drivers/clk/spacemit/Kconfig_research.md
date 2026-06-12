# Research: sources/linux/drivers/clk/spacemit/Kconfig

## Purpose
Defines the configuration menu for SpacemiT clock controller unit drivers, including shared CCU support and SoC-specific K1 and K3 variants.

## Important APIs/Data Structures
- Kconfig symbols:
  - `SPACEMIT_CCU`
  - `SPACEMIT_K1_CCU`
  - `SPACEMIT_K3_CCU`
- Selected helper subsystems: `AUXILIARY_BUS` and `MFD_SYSCON`.

## Control Flow
This file acts only at configuration time. Selecting a SoC-specific symbol pulls in the shared `SPACEMIT_CCU` support and the auxiliary subsystems needed by the implementation objects listed in the paired `Makefile`.

## Dependencies
- Menu visibility depends on `ARCH_SPACEMIT || COMPILE_TEST`.
- K1 and K3 symbols both select the common CCU symbol.

## Integration Points
- Feeds the SpacemiT `Makefile` object selections.
- Encodes the layering where the shared CCU core is a prerequisite for SoC-specific frontends.

## Risks
- Because the shared symbol is hidden and only selected indirectly, build/debug workflows need to understand that K1/K3 imply the core CCU pieces.
- The file documents only build relationships, not runtime topology, so integration assumptions live elsewhere.

## Test/Build Signals
- Primary signal is kconfig dependency/selection behavior.
- `COMPILE_TEST` support allows broad build coverage without SpacemiT hardware.
- No runtime tests are present here.
