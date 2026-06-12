# Research: sources/linux/include/linux/nls.h

## Purpose
Declares native language support (NLS) charset tables and Unicode conversion helpers used by filesystems and name handling code.

## Important APIs/Data Structures
`wchar_t` is a 16-bit code unit and `unicode_t` is 32-bit. `nls_table` contains charset name, character-to-Unicode and Unicode-to-character callbacks, charset-specific charset2lower/charset2upper tables, module owner, and list node. APIs register/unregister/load/unload NLS tables, load defaults, and convert UTF-8/UTF-16/UTF-32. Inline helpers lower/upper-case bytes, compare case-insensitively, and map `char2uni` success to a fallback `?`.

## Control Flow
Filesystems load an NLS table for a charset, call conversion/case helpers while parsing filenames, and unload the table when done. Registration binds table lifetime to a module.

## Dependencies
Depends on module/list infrastructure, string helpers, and UTF conversion implementations.

## Integration Points
Used by FAT, ISO9660, CIFS-style and other filesystem/name conversion paths needing charset-specific behavior.

## Risks
Charset callbacks may return variable byte lengths up to `NLS_MAX_CHARSET_SIZE`. Case tables are byte-oriented and not full Unicode case folding. Missing charset modules must be handled by callers.

## Test/Build Signals
Build with NLS charsets as built-in/modules. Tests should cover charset load/unload, UTF conversions, invalid byte sequences, case-insensitive comparisons, and module alias loading through `MODULE_ALIAS_NLS`.
