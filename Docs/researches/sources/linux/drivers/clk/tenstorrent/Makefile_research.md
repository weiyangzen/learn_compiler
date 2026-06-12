# Research: sources/linux/drivers/clk/tenstorrent/Makefile

## Purpose
This Makefile connects the Tenstorrent Atlantis PRCM clock driver source file to the Kbuild system.

## Important APIs/Data Structures
- Single build rule: `obj-$(CONFIG_TENSTORRENT_ATLANTIS_PRCM) += atlantis-prcm.o`.

## Control Flow
The file has only build-time control flow. When `CONFIG_TENSTORRENT_ATLANTIS_PRCM` is enabled, Kbuild compiles and links `atlantis-prcm.o`; otherwise nothing in this directory is built.

## Dependencies
- Depends indirectly on the Kconfig symbol defined in the sibling `Kconfig`.
- Uses standard kernel Kbuild `obj-*` semantics.

## Integration Points
- Couples configuration choice to the implementation file.
- Keeps the Tenstorrent subtree minimal and self-contained, which makes it easy to audit what enabling the symbol actually builds.

## Risks
- There is no aggregation of multiple objects; any future split of the driver would require Makefile changes.
- Build coverage is all-or-nothing around a single object, so broken code in `atlantis-prcm.c` blocks the whole feature.

## Test/Build Signals
- The build signal is straightforward: the object should appear only when the config symbol is set.
- No tests or generated artifacts are defined here.
