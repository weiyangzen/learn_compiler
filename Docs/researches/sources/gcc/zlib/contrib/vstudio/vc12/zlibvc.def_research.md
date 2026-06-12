# Research: sources/gcc/zlib/contrib/vstudio/vc12/zlibvc.def

## Purpose
Provides the DEF-based export manifest for the Visual Studio 2013 zlib Windows DLL, including both core library and MiniZip/unzip symbols.

## Important APIs/data structures
- Contains `VERSION 1.3.1`.
- Core exports cover compression, decompression, `gz*` file APIs, checksum APIs, and compile-flag/version helpers.
- Contrib exports cover unzip navigation and reading plus minizip writing, raw-close, ZIP64, and Win32 filefunc helpers.
- Exports the newer checksum-combination operator family at the end of the list.

## Control flow
- Static ABI declaration for the linker; symbol names are assigned fixed ordinals.
- Export ordering mirrors historical accumulation: base zlib APIs first, contrib archive APIs next, later additions appended afterward.

## Dependencies
- Depends on the vc12 project configuration and all implementation objects named in the file.
- Consumes symbols from zlib core and contrib MiniZip/unzip code.

## Integration points
- Bridges the `contrib/vstudio` project system with the implementation in files like `crc32.c` and `zip.c`.
- Allows Windows applications built against the vc12 DLL to use MiniZip without separate static linkage.

## Risks
- Manual DEF maintenance can lag behind implementation changes.
- Ordinal stability matters for binary consumers and constrains future cleanup.
- Combining official zlib and contrib APIs in one DLL means any ABI break has a wider blast radius.

## Test/build signals
- The existence of this file signals a supported vc12 DLL packaging path.
- Inclusion of both legacy and newer APIs suggests compatibility maintenance across zlib releases.
- It does not define tests; verification depends on linker success and consumer import checks.
