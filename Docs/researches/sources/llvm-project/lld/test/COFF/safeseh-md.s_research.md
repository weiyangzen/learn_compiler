# Research: sources/llvm-project/lld/test/COFF/safeseh-md.s

## Purpose
Tests SafeSEH table generation when an object references the MSVC `_except_handler3` handler provided through an import-style library definition.

## Important APIs/Data Structures
`split-file`, `llvm-mc`, `llvm-lib -def`, `lld-link -safeseh`, and `llvm-readobj --coff-load-config`.

## Control Flow
The test splits assembly and a DEF file, builds an object and a small library, links with SafeSEH enabled, and dumps the load config.

## Dependencies
Depends on i686 COFF, SafeSEH metadata, DEF-based library creation, and load-config table emission.

## Integration Points
Covers the compatibility path for MSVC exception-handler symbols that affect SafeSEH validation and table contents.

## Risks
Incorrect special handling could reject common CRT exception handlers or omit required table entries.

## Test/Build Signals
The load-config dump must contain an `SEHTable` with one address entry.
