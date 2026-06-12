# Research: sources/linux/fs/nls/Makefile

## Purpose
This Makefile maps NLS Kconfig symbols to the object files built into the kernel or as modules. It is the build bridge between charset configuration and the concrete NLS conversion table implementations.

## Important APIs and Data Structures
- `obj-$(CONFIG_NLS) += nls_base.o` builds the NLS core.
- `obj-$(CONFIG_NLS_CODEPAGE_*)` entries build DOS/Windows codepage modules.
- `obj-$(CONFIG_NLS_ISO8859_*)`, `obj-$(CONFIG_NLS_KOI8_*)`, and `obj-$(CONFIG_NLS_UTF8)` entries build common charset modules.
- `obj-$(CONFIG_NLS_MAC_*)` entries build Mac codepage modules, including the listed `mac-celtic.o`, `mac-centeuro.o`, `mac-croatian.o`, `mac-cyrillic.o`, and `mac-gaelic.o`.
- Some symbols intentionally map to multiple objects, such as `CONFIG_NLS_CODEPAGE_932` building both Shift-JIS and EUC-JP support.

## Control Flow
kbuild expands each `obj-$(CONFIG_...)` assignment based on whether the symbol is `y`, `m`, or unset. Selected objects are built into the containing object for built-in support or emitted as modules for modular support.

## Dependencies
The file depends on symbols defined in `fs/nls/Kconfig` and source files in the same directory. It follows standard Linux kbuild syntax and expects each object to export/register an NLS table or utility implementation compatible with `nls_base`.

## Integration Points
The Kconfig file supplies the `CONFIG_NLS_*` values. The generated objects integrate with the NLS core through module initialization functions such as `register_nls()` in individual charset files. Filesystems that request charset support rely on this Makefile to include the relevant conversion table in the build.

## Risks
Any mismatch between Kconfig symbols and object names silently omits a charset or tries to build a missing object. Multi-object mappings must remain intentional; changing them can alter which charset names become available. Since Mac charset modules share nearly identical generated structure, copy/paste or symbol/object naming drift is the main maintenance risk.

## Test/Build Signals
Build matrix signals include selecting each listed `CONFIG_NLS_*` as built-in and module, verifying the expected `.o` or `.ko` appears, and checking that modules register the charset name advertised by their source file. A simple `make fs/nls/` with representative configs catches missing object mappings.
