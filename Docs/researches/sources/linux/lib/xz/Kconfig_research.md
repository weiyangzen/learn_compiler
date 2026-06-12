# Research: sources/linux/lib/xz/Kconfig

## Purpose
`xz/Kconfig` defines kernel configuration switches for XZ decompression support, optional BCJ filter decoders, optional MicroLZMA support, and the in-kernel XZ decoder tester.

## Important APIs and Data Structures
- `CONFIG_XZ_DEC` enables the XZ decompressor as built-in or module and selects `CRC32`.
- `CONFIG_XZ_DEC_X86`, `CONFIG_XZ_DEC_POWERPC`, `CONFIG_XZ_DEC_ARM`, `CONFIG_XZ_DEC_ARMTHUMB`, `CONFIG_XZ_DEC_ARM64`, `CONFIG_XZ_DEC_SPARC`, and `CONFIG_XZ_DEC_RISCV` enable architecture-specific BCJ filters and select `CONFIG_XZ_DEC_BCJ`.
- `CONFIG_XZ_DEC_MICROLZMA` enables the MicroLZMA API.
- `CONFIG_XZ_DEC_BCJ` is an internal bool selected by individual BCJ options.
- `CONFIG_XZ_DEC_TEST` builds the decompressor test character device and depends on `CONFIG_XZ_DEC`.

## Control Flow
Selecting `XZ_DEC` makes the base decompressor available. Within that menu, each BCJ decoder defaults to enabled unless hidden by non-EXPERT configuration and selects generic BCJ support. `XZ_DEC_MICROLZMA` is opt-in. Outside the `if XZ_DEC` block, the hidden `XZ_DEC_BCJ` symbol aggregates BCJ needs, and `XZ_DEC_TEST` offers a module for feeding `.xz` files into the decoder.

## Dependencies
The configuration file depends on Kconfig's `tristate`, `bool`, `select`, `depends on`, `default`, and `if` semantics. It directly selects `CRC32` for the base decoder and ties tester availability to `XZ_DEC`.

## Integration Points
The symbols are consumed by `xz/Makefile` and `xz_private.h` to decide which objects and preprocessor feature macros are active. Kernel image decompression, filesystems, and modules that need XZ decompression depend on this configuration surface.

## Risks
- Enabling many BCJ filters increases code size; disabling a needed architecture filter can make valid XZ streams unsupported.
- `XZ_DEC_TEST` exposes a diagnostic character-device path and should normally stay disabled outside decoder development.
- MicroLZMA is intentionally off by default and should be enabled only for users that need its compact stream variant.

## Test/Build Signals
- Build matrix should include `XZ_DEC=y`, `XZ_DEC=m`, no BCJ filters, all BCJ filters, `XZ_DEC_MICROLZMA=y`, and `XZ_DEC_TEST=m`.
- Configuration tests should confirm that BCJ-specific symbols select `XZ_DEC_BCJ` and that `XZ_DEC_TEST` cannot be enabled without `XZ_DEC`.
