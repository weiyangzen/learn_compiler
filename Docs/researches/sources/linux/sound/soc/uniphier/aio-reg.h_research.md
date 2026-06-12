# Research: sources/linux/sound/soc/uniphier/aio-reg.h

## Purpose

`aio-reg.h` centralizes UniPhier AIO register offsets and bit definitions. It gives the common AIO core, DMA code, port programming, PLL control, and IEC61937/SRC handling code symbolic access to the hardware register layout.

## Important APIs/Data Structures

This file is macro-only. Important groups include:

- Software mapping registers: `A2CHNMAPCTR0()`, `A2RBNMAPCTR0()`, `A2IPORTNMAPCTR*()`, `A2OPORTNMAPCTR*()`, `A2IIFNMAPCTR0()`, and `A2OIFNMAPCTR0()`.
- Control/PLL/input registers: `A2APLLCTR*`, `A2EXMCLKSEL0`, `A2AIOINPUTSEL`, and related masks.
- Interrupt registers: `INTCHIM`, `INTRBIM`, `INTCHID`, and `INTRBID`.
- Input/output port registers: `IPORTMX*`, `OPORTMX*`, `PBINMX*`, and `PBOUTMX*`.
- DMA and ring-buffer registers: `CDA2D_*`, `CDA2D_CHMX*`, and `CDA2D_RBMX*`.
- IEC61937 helper macro `SBF_()` and pause/repetition-field constants.

## Control Flow

The header has no executable control flow. Its macro layout encodes the hardware address space by block and selector index. Callers compute register addresses by passing virtual map indices into macros and combine masks/values for `regmap_update_bits()` or direct register writes.

## Dependencies

It includes `<linux/bitops.h>` for `BIT()` and `GENMASK()`. Some IEC61937 macros depend on constants from `aio.h`, so inclusion order matters in code that uses the IEC-related definitions.

## Integration Points

The register definitions are the coupling layer between `struct uniphier_aio_swmap` selectors in SoC data files and the shared AIO register programming code. The DMA component uses `CDA2D_*` and ring-buffer definitions, while CPU DAI and port code use the input/output port, software-map, PLL, sample-rate, mute, volume, and S/PDIF register macros.

## Risks

Because this header models register layout as preprocessor arithmetic, wrong selector values in SoC tables lead to valid but incorrect addresses. Mask/value pairs must be kept consistent; several fields use shifted encoded values rather than plain enums. Some register names are similar across input and output blocks, increasing the risk of programming the wrong path. The IEC61937 macros rely on frame constants from outside this header.

## Test/Build Signals

Build validation is mostly compile-time: all users must include prerequisites for `BIT`, `GENMASK`, and IEC constants. Runtime validation is indirect through successful AIO probe and correct audio behavior: PLL setup, port routing, S/PDIF pause/repetition programming, ring-buffer interrupt handling, and DMA pointer updates should all exercise these definitions.
