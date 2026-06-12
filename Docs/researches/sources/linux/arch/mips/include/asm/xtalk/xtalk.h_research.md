# Research: sources/linux/arch/mips/include/asm/xtalk/xtalk.h

## Purpose
Defines the fundamental XTalk interconnect address and widget identifier types for SGI-style MIPS systems. It establishes how widgets, ports, and packed XIO addresses are represented.

## Important APIs/Data Structures
Key structs: `struct xtalk_piomap_s`. Key typedefs: `xwidgetnum_t`, `xwidget_part_num_t`, `xwidget_rev_num_t`, `xwidget_mfg_num_t`, `xtalk_piomap_t`. Prominent macros/constants: `XWIDGET_NONE`, `XWIDGET_PART_NUM_NONE`, `XWIDGET_REV_NUM_NONE`, `XWIDGET_MFG_NUM_NONE`, `XIO_NOWHERE`, `XIO_ADDR_BITS`, `XIO_PORT_BITS`, `XIO_PORT_SHIFT`, `XIO_PACKED`, `XIO_ADDR`, `XIO_PORT`, `XIO_PACK`.

## Control Flow
Compile-time address-packing macros dominate; there is no runtime logic in the header.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by XTalk/XWidget support code and drivers that speak the SGI crossbar/widget interconnect model.

## Risks
Bad bitfield definitions break device addressing across the whole fabric.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
