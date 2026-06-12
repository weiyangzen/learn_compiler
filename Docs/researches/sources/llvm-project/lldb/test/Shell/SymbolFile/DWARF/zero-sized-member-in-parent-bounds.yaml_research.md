# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/zero-sized-member-in-parent-bounds.yaml

## Purpose
This YAML object test checks that LLDB accepts a zero-sized member located exactly at its parent type's byte-size boundary.

## Important APIs/data structures
The YAML describes an ELF object with DWARF for `struct Bar` of size zero and `struct Foo` of size four containing member `mem` at offset `0x04` with type `Bar`.

## Control flow
`yaml2obj` materializes the object, then `lldb-test symbols --name=Foo --find=type` verifies that LLDB can load and print the type.

## Dependencies
It uses `yaml2obj`, `lldb-test`, and `FileCheck`.

## Integration points
It targets DWARF member bounds validation, zero-sized type handling, and type lookup.

## Risks
A strict bounds check could reject offset equal to parent size, while a permissive implementation must still reject genuinely out-of-bounds nonzero members elsewhere.

## Test/build signals
Passing output starts with `Found 1 types:` for `Foo`, indicating the edge-boundary member did not invalidate the type.
