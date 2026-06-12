# Research: sources/linux/scripts/gendwarfksyms/gendwarfksyms.h

## Purpose
`gendwarfksyms.h` is the shared interface and data model for the `gendwarfksyms` utility.

## Important APIs/Data Structures
It declares option globals, logging/error macros, DWARF tag aliases, symbol structures and APIs, DIE states/fragments and APIs, cache helpers, processing state structs, DWARF processing entry points, type/version generation, and kABI rule APIs.

## Control Flow
The header itself has no runtime flow, but it defines the contracts between modules: symbol ingestion maps exports, DWARF processing populates DIE fragments, type generation expands them and calculates CRCs, and kABI functions optionally override stable ABI behavior.

## Dependencies
It includes DWARF/elfutils headers, libc headers, and kernel-style helper headers such as `hash.h`, `hashtable.h`, and `xalloc.h`.

## Integration Points
Every C implementation file in `scripts/gendwarfksyms` includes this header. The Makefile's object list corresponds to the module boundaries declared here.

## Risks
Changing shared structures can affect all phases of symbol processing. The logging macros call `exit(1)` on errors, so functions generally rely on fatal failure rather than recoverable error propagation.

## Test/Build Signals
The strongest signal is compiling all implementation files cleanly with this header. ABI-level validation comes from running the tool on representative objects and verifying symbol CRCs and symtypes output.
