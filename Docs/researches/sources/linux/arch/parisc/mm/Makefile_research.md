# Research: sources/linux/arch/parisc/mm/Makefile

## Purpose
Declares which PARISC memory-management objects are built into the architecture MM subsystem.

## Important APIs/Data Structures
Core object list: `obj-y := init.o fault.o ioremap.o fixmap.o`.
Optional object: `obj-$(CONFIG_HUGETLB_PAGE) += hugetlbpage.o`.

## Control Flow
Kbuild evaluates the unconditional and configuration-gated object lists at build time. There is no runtime logic; the file decides whether huge-page support code is linked into the architecture image.

## Dependencies
Depends on Kbuild variables and the `CONFIG_HUGETLB_PAGE` configuration symbol.

## Integration Points
This Makefile is the assembly point for the PARISC MM sources in this subset. It determines whether the page-fault, initialization, I/O remap, fixmap, and hugepage implementations become part of the built kernel.

## Risks
Misstating an object name or config guard would silently drop critical MM functionality or create unresolved-symbol failures elsewhere in the PARISC arch code.

## Test/Build Signals
Build signal: expected MM objects appear in the PARISC build, with `hugetlbpage.o` present only when huge pages are enabled.
Behavioral signals: boot reaches paging setup, page faults work, and huge page helpers are available when configured.
