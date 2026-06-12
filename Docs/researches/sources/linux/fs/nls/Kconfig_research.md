# Research: sources/linux/fs/nls/Kconfig

## Purpose
This file defines the kernel configuration menu for Native Language Support (NLS) and all selectable charset/codepage modules under `fs/nls`. It lets users choose the base NLS layer, default mount charset, DOS/Windows codepages, ISO/KOI8/UTF-8 encodings, Mac codepages used by HFS-family filesystems, and an internal UCS-2 utility option.

## Important APIs and Data Structures
- `menuconfig NLS` controls the base `nls_base` support as built-in, module, or disabled.
- `config NLS_DEFAULT` stores the default charset string, with `iso8859-1` as the default.
- `config NLS_CODEPAGE_*`, `NLS_ISO8859_*`, `NLS_KOI8_*`, `NLS_UTF8`, and `NLS_MAC_*` define tristate build symbols consumed by the NLS Makefile.
- `config NLS_UCS2_UTILS` is a tristate symbol without visible prompt, intended for internal selection by code needing UCS-2 helpers.

## Control Flow
Kconfig evaluation first presents `NLS`. All charset options are nested inside `if NLS`, so disabling the base menu hides and disables the individual codepage selections. The selected symbols become `CONFIG_NLS_*` values used during kbuild to include the corresponding object files.

## Dependencies
This file depends on the kernel Kconfig language and kbuild's convention that `CONFIG_*` symbols drive `obj-*` assignments. Its help text names filesystem users such as FAT, Joliet, NT, NCP, SMB, and HFS-family filesystems, but the actual dependency links are declared by those filesystems elsewhere.

## Integration Points
`sources/linux/fs/nls/Makefile` maps these symbols to object files such as `nls_cp437.o`, `nls_utf8.o`, and `mac-celtic.o`. Mount option parsing in filesystems can request a charset by name; if the matching NLS table is built in or loadable, the NLS core can provide conversion callbacks.

## Risks
The `NLS_DEFAULT` string is free-form; the help text warns that invalid values fall back to the built-in ISO-8859-1-compatible behavior. Kconfig symbol names must stay synchronized with Makefile entries and module charset names. Many options are broad user-facing compatibility settings, so renaming prompts or defaults can affect kernel configurations and filesystem filename behavior.

## Test/Build Signals
Build signals include `oldconfig/menuconfig` visibility under `NLS`, correct generation of `CONFIG_NLS_*` symbols, and successful builds for built-in and module selections. Runtime signals include filesystems resolving configured charset names and correctly reading/writing filenames encoded with selected codepages.
