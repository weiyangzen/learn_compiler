# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_masks.h

## Purpose
This auto-generated header defines bitfield shifts and masks for the `PSOC_RESET_CONF` register block. It complements the matching `_regs.h` file by describing how software enables reset sources and programs per-unit clock/reset control fields for the Gaudi2 platform-management and reset fabric.

## Important APIs/data structures
There are no functions or C structs in this file. The usable interface is the macro set:
- `PSOC_RESET_CONF_<unit>_<reset_kind>_CFG_EN_SHIFT` and `_MASK` for reset-source enable bits.
- `PSOC_RESET_CONF_<unit>_UNIT_RST_CTRL_EN_SHIFT` and `_MASK` style fields for grouped unit-reset control registers.
- `PSOC_RESET_CONF_<unit>_CLK_RST_CTRL_RST_SEL_SHIFT/_MASK` plus `CLK_DIS_SHIFT/_MASK` for final clock/reset routing registers.

The masks show the fanout width of each reset domain. Examples visible in the file include single-bit domains such as `PSOC`, `CPU`, and `PCIE_*`, multi-bit domains such as `ARC` (`0x3`), `SIF` and `SRAM` (`0xF`), `TPC_DIV` (`0x1F`), `HBM_DIV` (`0x3F`), and very wide domains such as `PLL_L` (`0xFFFFFFFF`).

## Control flow
The file contains no executable control flow. The expected driver flow, inferred from the naming, is:
1. Select a `PSOC_RESET_CONF` register address from the paired `_regs.h` header.
2. Use the mask/shift from this file to compose an enable bitmap for a specific reset trigger or clock/reset-control register.
3. Write the resulting value through MMIO as part of boot sequencing, fault recovery, firmware reset, FLR handling, watchdog handling, or clock gating.

## Dependencies
- Depends conceptually on `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_regs.h`, which supplies the corresponding MMIO addresses.
- Depends on generic Linux driver bitfield manipulation patterns such as masked writes and shift-based field packing, though no helper macros are included here.
- Shares the auto-generated register-schema contract used across Gaudi2 ASIC register headers.

## Integration points
- Low-level reset and bring-up code can combine these masks with `mmPSOC_RESET_CONF_*` addresses to arm or disarm reset causes for specific hardware islands.
- Platform-management logic can use the `*_CLK_RST_CTRL_*` fields to choose reset-source selectors and disable clocks for engines such as NICs, HBM MCs, TPC groups, rotators, and DMA blocks.
- Error-handling code can use the domain widths to understand how many replicated subunits a given reset register covers.

## Risks
- Writing with the wrong mask width can unintentionally reset multiple replicated engines at once; the file exposes several domains with widths larger than one bit.
- The large `PLL_L` mask and repeated `RST_SEL`/`CLK_DIS` fields suggest high-impact configuration points where malformed writes could destabilize clocks globally.
- As an auto-generated file, names are authoritative but semantics are terse; drivers must know whether a bit value enables a reset source, acknowledges it, or selects a reset tree. That behavior is inferred from naming, not documented here.
- The file does not encode read/modify/write requirements, reset defaults, or sequencing constraints.

## Test/build signals
- Build signal: header-only macro file with include guards; compile-time value comes from successful preprocessing and macro expansion.
- Consistency signal: every register family in the paired `_regs.h` file should have matching field macros here.
- Runtime signal: successful use would be observed indirectly through correct reset behavior, clock gating, and fault recovery, not through any logic in this file itself.
