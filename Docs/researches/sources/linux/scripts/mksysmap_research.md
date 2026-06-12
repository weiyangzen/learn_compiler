# Research: sources/linux/scripts/mksysmap

## Purpose
`mksysmap` is a sed filter for converting `nm -n` output into symbols suitable for `System.map` and kallsyms-style consumers.

## Important APIs/Data Structures
Its API is stdin to stdout through a sed script. The filter is organized by ignored symbol types, prefixes, suffixes, exact names, and substring patterns.

## Control Flow
Sed deletion commands remove debug, undefined, local, namespace-internal, thunk, CFI, CRC, export metadata, device table, architecture veneer, and module info symbols.

## Dependencies
It depends on sed regular expressions and expects input shaped like `nm -n <file>`.

## Integration Points
It is part of kernel image metadata generation; `System.map` is used by module-init tools, debugging tools, and profiling tools.

## Risks
The filter encodes architecture-specific symbol naming assumptions. New compiler/linker-generated symbols may leak into `System.map` until explicitly filtered.

## Test/Build Signals
A valid signal is stable, sorted symbol output with unwanted local/tooling symbols removed.
