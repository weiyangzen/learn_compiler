# Research: sources/linux/drivers/zorro/gen-devlist.c

## Purpose
Host build utility that converts the text `zorro.ids` database into C macro invocations in `devlist.h`.

## Important APIs/data structures
Important functions are `pq` for quote escaping and `main` for parsing. Data is line-oriented: manufacturer lines have four hex characters plus a name, and product lines are tab-prefixed with product IDs and descriptions. `MAX_NAME_SIZE` caps generated names.

## Control flow
The tool opens `devlist.h`, reads stdin, skips comments/blank lines, starts a `MANUF` block for each manufacturer, emits `PRODUCT` lines for tabbed products, and closes each manufacturer with `ENDMANUF`. Long product names are shortened at bracketed descriptions if possible; syntax or length errors abort with a line number.

## Dependencies
Depends only on the C host libc and the expected `zorro.ids` input format. It is invoked by the Zorro Makefile, not built into the kernel.

## Integration points
Its generated macros are included multiple times by `names.c` to build init-time string and lookup tables.

## Risks
Parser fragility is the main risk: spacing, tabs, and line length assumptions are strict. Product or manufacturer names exceeding limits abort the build. Quote escaping only handles double quotes, matching the expected database format.

## Test/build signals
Build signal is successful generation of `devlist.h`; failure messages identify syntax or name length problems.
