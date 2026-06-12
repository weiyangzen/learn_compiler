# Research: sources/linux/drivers/scsi/mvsas/mv_64xx.h

## Purpose
Defines 88SE64xx-family register offsets, PCI config registers, PHY vendor-specific registers, PRD format, SPI registers, and family limits used by `mv_64xx.c` and shared chip helpers.

## Important APIs/Data Structures
Defines `MAX_LINK_RATE` as 3.0 Gbps, enum groups for enhanced-mode hardware registers, PCI config registers, vendor-specific PHY registers, chip register bit masks, `MAX_SG_ENTRY` as 64, and `struct mvs_prd` with 64-bit address plus length.

## Control Flow
This header has no executable flow. It supplies symbolic offsets and bit masks consumed by register read/write helpers and the 64xx dispatch implementation.

## Dependencies
Includes `linux/types.h` and expects SAS link-rate constants from the including context. The register names are also used by generic macros in `mv_chips.h`.

## Integration Points
Included by `mv_64xx.c` before `mv_chips.h`, so shared inline helpers compile against this family's register offsets and PRD format. Its `MAX_LINK_RATE`, `MAX_SG_ENTRY`, and `struct mvs_prd` shape common dispatch callbacks.

## Risks
Register offsets are hardware ABI. The same symbolic names are also defined differently in `mv_94xx.h`, so only one family header should be active per compilation unit. The `iow16` style helpers in shared code rely on these offsets being used in the correct I/O memory or port context.

## Test/Build Signals
Build should compile `mv_64xx.c` with this header and confirm no symbol collisions with the 94xx header. Hardware smoke tests should verify register programming during init, PRD table layout, and 3.0 Gbps link-rate reporting.
