# Research: sources/linux/drivers/video/fbdev/aty/ati_ids.h

## Purpose

`ati_ids.h` is a table-like header of ATI PCI device ID macros. The file notes that the IDs came from XFree86 and are kept here to simplify synchronization; in this local subset it is documented as only used by `radeonfb`.

## Important APIs and Data Structures

- The file defines many `PCI_CHIP_*` macros mapping symbolic ATI chip names to 16-bit PCI device IDs.
- Families represented include Mach32/Mach64, Rage128, Radeon/R100/R200/R300/R350/R360/R420/R423/RV series, RS integrated chipsets, and related mobile variants.
- There are no functions, structs, or arrays; each entry is a preprocessor constant.

## Control Flow

There is no runtime control flow. Inclusion makes symbolic constants available for PCI ID tables or chipset switch statements in other source files.

## Dependencies

The header depends only on the C preprocessor. It does not include other headers or require kernel types. Consumers must include it where raw PCI device IDs are needed.

## Integration Points

- Intended consumer in this directory is `radeonfb` according to the file comment.
- Rage128 IDs overlap conceptually with `aty128fb.c`, but that driver uses `PCI_DEVICE_ID_ATI_*` constants from standard PCI headers rather than this local header.
- Any driver using these macros can build clearer PCI tables without repeating numeric IDs.

## Risks

- The list is static and can drift from authoritative PCI ID sources.
- Because these are macros rather than typed records, duplicate or incorrect IDs are only detected by consumer behavior or manual review.
- Naming is historically inherited and inconsistent in casing for some variants, so automated generation or comparison scripts must preserve exact macro names.

## Test and Build Signals

- Build signal is successful preprocessing/compilation of consumers that include this header.
- Functional signal is correct PCI matching in consumers such as Radeon framebuffer code; a wrong ID would usually appear as a device not probing or probing under an incorrect chipset path.
