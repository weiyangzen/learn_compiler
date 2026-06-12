# Research: sources/linux/sound/hda/codecs/ca0132_regs.h

## Purpose

This header defines the Creative CA0132 DSP memory map and DMA controller register layout used by the CA0132 HD-audio codec driver. It contains no executable code; it is a dense set of symbolic offsets, bit positions, masks, address-range predicates, and offset-conversion macros for DSP X/Y/UC memory spaces, auxiliary RAM regions, and the DSP DMAC block.

## Important APIs/Data Structures

- Header guard: `__CA0132_REGS_H`.
- DSP debug control macros: `DSP_CHIP_OFFSET`, `DSP_DBGCNTL_*`, and execution/state bit masks.
- DSP memory region macros: `XRAM_*`, `YRAM_*`, `UC_*`, `AXRAM_*`, and `AYRAM_*` define base offsets, channel counts, channel increments, and instance-address calculations.
- DSP DMAC register macros: `DSPDMAC_DMACFG_*`, `DSPDMAC_DSPADROFS_*`, `DSPDMAC_DSPADRWOFS_*`, `DSPDMAC_DSPADRGOFS_*`, `DSPDMAC_XFRCNT_*`, `DSPDMAC_IRQCNT_*`, `DSPDMAC_AUDCHSEL_*`, `DSPDMAC_CHNLSTART_*`, `DSPDMAC_CHNLSTATUS_*`, `DSPDMAC_CHNLPROP_*`, and `DSPDMAC_ACTIVE_*`.
- Range and conversion helpers: `X_RANGE_*`, `Y_RANGE_*`, `UC_RANGE`, `X_OFF`, `AX_OFF`, `Y_OFF`, `AY_OFF`, `UC_OFF`, `X_EXT_MAIN_SIZE`, `X_EXT_AUX_SIZE`, `Y_EXT_MAIN_SIZE`, and `Y_EXT_AUX_SIZE`.
- Sentinel constants: `DSP_AUX_MEM_BASE` and `INVALID_CHIP_ADDRESS`.

## Control Flow

There is no runtime control flow in this header. The control behavior is implicit in macro expansion: callers compute register addresses with `*_INST_OFFSET(chan)`, isolate or compose bitfields using the `*_LOBIT`, `*_HIBIT`, and `*_MASK` constants, and decide whether a DSP transfer falls into main, auxiliary, extended, or unified memory ranges with the `*_RANGE_*` helpers.

## Dependencies

The header has no include dependencies of its own. It assumes standard C preprocessor arithmetic and integer constants supplied by including driver code. Its macros are intended for CA0132 driver code that performs DSP memory and DMA register access through the surrounding HDA codec transport.

## Integration Points

- Included by the CA0132 codec implementation to map logical DSP memory operations to chip addresses.
- The memory range macros gate whether data belongs in XRAM/YRAM/UC or the auxiliary AX/AY windows.
- The DMAC register macros support channel setup, DSP address offsets, transfer counts, interrupt counts, channel start/status, channel properties, and active-channel state.

## Risks

- Macro-only arithmetic has no type checking; callers can pass out-of-range addresses or sizes and receive misleading boolean results if overflow or unsigned wrap occurs.
- Many fields are hard-coded hardware constants. A wrong bit position or mask would silently corrupt DMA setup or DSP memory access.
- The extended X/Y helpers split transfers between main and auxiliary memory; boundary mistakes around `X_END`, `Y_END`, `AX_END`, and `AY_END` can cause off-by-one programming errors.
- There is no local validation for channel numbers used by `*_INST_OFFSET(chan)`.

## Test/Build Signals

- Build signal is compile-time only: successful compilation of CA0132 users verifies macro names and syntax.
- Functional validation requires hardware or codec-driver tests that exercise DSP memory access, DMA channel setup, boundary-crossing transfers, and invalid-address handling.
- A focused static check can compare generated offsets and masks against the CA0132 hardware specification, but this file has no standalone unit-test surface.
