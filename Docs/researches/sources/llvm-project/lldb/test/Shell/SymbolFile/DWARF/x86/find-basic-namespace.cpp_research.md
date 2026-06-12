# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-basic-namespace.cpp

## Purpose
This test checks LLDB namespace lookup by basename and context across non-accelerated DWARF, Mach-O DWARF, and DWARF v5 accelerator-table builds.

## Important APIs/data structures
The source declares namespaces named `foo` in different scopes and a `not_there` negative query. The relevant API is `lldb-test symbols --find=namespace`.

## Control flow
The file is built for Linux with `-gno-pubnames`, for macOS, and for Linux DWARF v5 with `-gpubnames`; each artifact is searched for `foo`, searched with `--context=context`, and searched for an absent name.

## Dependencies
It uses `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, `FileCheck`, and requires `lld`.

## Integration points
The test covers namespace indexing in `SymbolFileDWARF`, accelerator-table discovery, and compiler-context formatting used by symbol lookup tools.

## Risks
Namespace entries can be omitted from accelerator indexes or incorrectly deduplicated when identical basenames appear in multiple contexts.

## Test/build signals
Passing runs show the expected namespace count for `foo`, context details when requested, empty output for `not_there`, and `.debug_names` section presence in the DWARF v5 pubnames build.
