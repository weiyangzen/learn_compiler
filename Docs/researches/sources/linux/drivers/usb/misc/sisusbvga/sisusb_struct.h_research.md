# Research: sources/linux/drivers/usb/misc/sisusbvga/sisusb_struct.h

## Purpose
This header defines the mode-setting data structures used by the sisusbvga driver's SiS display initialization and mode-switching logic.

## Important APIs/data structures
The file defines table record types: `struct SiS_St` for standard modes, `struct SiS_StandTable` for VGA sequencer/CRTC/attribute/graphics register sets, `struct SiS_StResInfo_S` and `struct SiS_ModeResInfo` for resolution metadata, `struct SiS_Ext` for extended mode IDs, `struct SiS_Ext2` for reference timing entries, `struct SiS_CRT1Table` for CRT1 register bytes, and `struct SiS_VCLKData` for clock programming.

`struct SiS_Private` aggregates register base addresses, current mode flags, and pointers to the mode tables consumed by the mode-setting code.

## Control flow
This header has no executable control flow. It establishes the memory layouts that table data in `sisusb_tables.h` must use and that mode-setting functions index into.

## Dependencies
The structures use fixed-width kernel integer types available in normal kernel C compilation. `struct SiS_Private` contains pointers to the table types defined earlier in the same header and a generic `void *sisusb` back pointer to the driver object.

## Integration points
`sisusb.h` includes this header, and `sisusb_tables.h` populates arrays of these types. The implementation's mode initialization code can fill `SiS_Private` with I/O port bases and table pointers, then program the SiS315 graphics core from those records.

## Risks
These structures mirror hardware table formats; changing field order or size would corrupt mode programming. Many fields are byte-sized hardware register values, so overflow or sign mistakes can be subtle. The generic back pointer requires consumers to agree on the concrete driver object type.

## Test/build signals
Build signals include successful compilation of table initializers in `sisusb_tables.h` against these definitions. Runtime signals include correct mode lookup, register programming, pixel clock selection, and absence of structure-size or initializer warnings when building sisusbvga.
