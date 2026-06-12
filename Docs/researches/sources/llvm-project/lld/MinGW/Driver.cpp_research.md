# Research: sources/llvm-project/lld/MinGW/Driver.cpp

## Purpose
Implements the MinGW/GNU-style linker frontend as a translator from Unix-like options to `lld-link` COFF options, then invokes the COFF driver in MinGW mode.

## Important APIs/Data Structures
Important pieces are `MinGWOptTable`, `printHelp`, `getQuotingStyle`, `findFile`, `searchLibrary`, `isI386Target`, and `lld::mingw::link`. The generated `Options.inc` supplies option IDs and parser metadata.

## Control Flow
`link` creates a `CommonLinkerContext`, parses response files and arguments, handles help/version/no-input cases, constructs `linkArgs` beginning with `lld-link -lldmingw`, translates entry/subsystem/output/debug/build-id/security/LTO/machine/library options, resolves `-l` libraries through `-L` paths, manages push/pop state for static and whole-archive modes, optionally prints commands, destroys the common context, then calls `coff::link`.

## Dependencies
Depends on common LLD driver/context/error/version utilities, LLVM option parsing, command-line response expansion, filesystem/path support, host triple detection, target triples, and the COFF driver's `link` entry point.

## Integration Points
This is the user-facing compatibility layer for MinGW invocations. It shares option concepts with `Options.td` and hands all actual PE/COFF linking to `lld/COFF` with the hidden `-lldmingw` flag.

## Risks
Translation compatibility is subtle: GNU option spellings, defaults, library search order, i386 underscore stripping, build-id/debug defaults, and ignored plugin options must match real toolchains closely enough for GCC/clang drivers and build systems. Context destruction before COFF re-entry is important.

## Test/Build Signals
Build signals include generated option table compilation. Test signals include MinGW driver lit tests that check translated `-###` output, library search, machine selection, LTO options, and COFF behavior under `-lldmingw`.
