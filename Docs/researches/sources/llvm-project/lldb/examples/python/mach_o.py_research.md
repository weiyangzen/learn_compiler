# Research: sources/llvm-project/lldb/examples/python/mach_o.py

## Purpose
`mach_o.py` is a standalone Mach-O inspection utility used from Python to parse skinny and universal Mach-O files, print headers/load commands/sections/symbols, dump section bytes, find mangled names, compare section contents between files, and run a small interactive shell. It is not an LLDB command module; it is an example parser that depends on helper modules from the same example area.

## Important APIs and Data Structures
The top-level constants model Mach-O magic values, file types, header flags, load commands, CPU types, VM protections, and symbol-table type bits. `Mach` is the facade: `parse()`, `extract()`, `dump_*()`, `compare()`, and `unpack()` dispatch to either `Mach.Skinny` or `Mach.Universal` after reading `Mach.Magic`.

`Mach.Arch`, `Mach.Magic`, `Mach.FileType`, `Mach.Flags`, and `Mach.LoadCommand.Command` wrap numeric fields with names. `Mach.Universal` holds fat-header metadata and `ArchInfo` entries, each containing a nested `Mach.Skinny` parser for one architecture slice. `Mach.Skinny` owns the header fields, `commands`, `segments`, `sections`, `symbols`, and file extractor. Load-command subclasses parse specialized payloads: dylib names, dyld paths, thread state, dyld info offsets, dynamic symbol-table offsets, UUIDs, data blobs, encryption info, and segments. `Mach.Section` models section records and extracts bytes. `Mach.NList` models symbol-table entries and string-table lookups.

## Control Flow
`Mach.parse()` opens a path, wraps it in `file_extract.FileExtract`, and calls `unpack()`. The magic value selects skinny versus universal parsing. Universal parsing reads fat arch records in big endian, seeks to each slice offset, reads that slice magic, and parses a nested skinny file. Skinny parsing reads the Mach header, switches byte order from magic, skips the 64-bit reserved word when needed, then loops over `ncmds` through `unpack_load_command()`. The load-command dispatcher first reads the generic command and size, replaces it with a specialized subclass for known command IDs, unpacks payload fields, and skips to the command end.

The CLI builds options with `optparse`. `--compare` parses two files and compares section contents. Otherwise default output is header plus load commands unless a more specific dump option is set. Interactive mode uses `cmd.Cmd` methods for header, load, sections, and symtab commands.

## Dependencies
External Python modules are `cmd`, `optparse`, `re`, `struct`, `string`, `io`, `sys`, and `uuid`. Local dependencies are `dict_utils.Enum` for enum display and `file_extract.FileExtract` for endian-aware binary reads, seek stacks, C strings, and memory/file addressing.

## Integration Points
The parser integrates with the command line and with local binary-extraction helpers. It can emit section data to an output file, including special `--extract-modules` handling for `__apple_ast`. Symbol extraction and mangled-name filtering can feed downstream scripts through stdout or a file handle passed to `dump_symbol_names_matching_regex()`.

## Risks
Several code paths are Python 2-era: `data.encode("hex")`, text-mode `open()` for binary data, `string.find`, and byte/string assumptions can fail under Python 3. `get_symtab()` appears to overwrite `symtab_offset` with `stroff` in the in-memory path, which risks reading symbols from the wrong offset. Unknown load commands are only skipped, not decoded. Universal-file comparison is explicitly unsupported. Section writes use text mode, which is unsafe for arbitrary bytes.

## Test/Build Signals
There are no in-file tests. Useful smoke signals are running the script against known Mach-O files with `-H`, `-l`, `-S`, `-s`, `--section`, and `--compare`. Valid output depends on local helper modules being importable and on a runtime whose byte/string behavior matches the parser.
