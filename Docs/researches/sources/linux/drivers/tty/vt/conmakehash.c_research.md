# Research: sources/linux/drivers/tty/vt/conmakehash.c

## Purpose
`conmakehash.c` is a host build tool that converts a console Unicode mapping file, normally `cp437.uni`, into C arrays used to initialize the kernel default font-to-Unicode map.

## Important APIs/data structures
The program defines `MAX_FONTLEN` as 256, `typedef unsigned short unicode`, `unitable[MAX_FONTLEN][255]`, and `unicount[MAX_FONTLEN]`. Important functions are `usage()`, `getunicode()`, `addpair()`, and `main()`.

The generated output defines `u8 dfont_unicount[256]` and `u16 dfont_unitable[n]`, where the count array gives the number of Unicode mappings per font position and the flat table stores the corresponding Unicode values.

## Control flow
`main()` accepts a chartable path or `-` for stdin, plus currently unused optional hash parameters retained in the usage signature. It assumes a fixed 256-character default font and clears per-glyph counts. Each input line is trimmed, comments and blanks are skipped, and then a font position or font-position range is parsed.

For a single font position, the program accepts a list of `U+hhhh` Unicode values. For a range, it accepts either `idem`, which maps each glyph to the same numeric code, or a Unicode range of the same length. `addpair()` rejects duplicate mappings, ignores values above `0xfffe`, and exits if more than 255 Unicode values are assigned to one glyph. After parsing all input, the tool prints an auto-generated C file containing the count array and flattened Unicode table.

## Dependencies
This is a host-side C program depending only on standard C library headers and `sysexits.h`. In the build it is invoked by the VT Makefile to generate `consolemap_deftbl.c` from `cp437.uni`.

## Integration points
`consolemap.c` declares `extern u8 dfont_unicount[]` and `extern u16 dfont_unitable[]` and uses them in `con_set_default_unimap()` to load the default console Unicode map. The generated file is compiled as `consolemap_deftbl.o` when console translations are enabled.

## Risks
Input parsing is strict about `U+` values being exactly four hex digits, so mappings outside the BMP are ignored or unsupported. Long lines only warn and may be partially parsed. The fixed font length is correct for the default map but not a general font converter. The global over-provisioned table is simple but enforces a 255-mapping limit per glyph.

## Test/build signals
Build signals include successful host compilation of `conmakehash` and generation of `consolemap_deftbl.c`. Functional checks include running it on `cp437.uni`, verifying nonzero counts for expected glyphs, rejecting malformed ranges, ignoring duplicate pairs, and confirming the generated symbols link with `consolemap.o`.
