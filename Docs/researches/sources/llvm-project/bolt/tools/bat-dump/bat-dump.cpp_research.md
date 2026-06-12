# Research: sources/llvm-project/bolt/tools/bat-dump/bat-dump.cpp

## Purpose
This utility reads an ELF binary containing a BOLT Address Translation table, optionally dumps all BAT records, and translates supplied addresses through the table.

## Important APIs/data structures
Key APIs include `BoltAddressTranslation`, `ELFObjectFileBase`, `SectionRef`, `ELFSymbolRef`, LLVM command-line options `InputFilename`, `Translate`, and `DumpAll`, and a `std::map<uint64_t, StringRef>` mapping function addresses to names.

## Control flow
`main` parses options, validates the input file, creates an LLVM binary object, and dispatches only ELF files to `dumpBATFor`. That function locates the BAT section, parses it, optionally dumps tables, builds a function-symbol map, and translates each requested address relative to the nearest preceding function symbol.

## Dependencies
It depends on LLVM object-file readers, support/error utilities, command-line parsing, and BOLT profile BAT serialization.

## Integration points
The tool integrates with optimized binaries that contain `BoltAddressTranslation::SECTION_NAME` and exposes BOLT profile address-translation data for debugging.

## Risks
The address-to-function lookup assumes the nearest preceding function symbol owns an address. Stripped or unusual symbol tables can produce `No function symbol found` even when BAT data exists.

## Test/build signals
Success requires parsing an ELF BAT section; malformed or missing BAT data produces explicit error messages and exit code one.
