# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/YamlSymbolIndex.cpp

## Purpose
Implements a YAML-backed exact symbol index for clang-include-fixer.

## Important APIs/Data Structures
Defines `YamlSymbolIndex::createFromFile`, `createFromDirectory`, and `search`. The instance stores a vector of `SymbolAndSignals` parsed from YAML.

## Control Flow
`createFromFile` loads a text memory buffer and parses symbol infos from YAML. `createFromDirectory` walks upward from a directory looking for a named database file and returns the first loadable index. `search` linearly scans symbols for exact `getName()` matches.

## Dependencies
Depends on `YamlSymbolIndex.h`, LLVM `MemoryBuffer`, filesystem/path, small vectors, error codes, and `find_all_symbols::ReadSymbolInfosFromYAML`.

## Integration Points
Standalone include-fixer tooling can locate a YAML database near the edited file and add this index to `SymbolIndexManager`.

## Risks
Search is linear, unlike `InMemorySymbolIndex`'s map. Directory walking stops when `Directory` becomes empty and may not handle all root path edge cases equally across platforms. YAML parse failures are not distinguished from empty parsed symbol sets by this wrapper.

## Test/Build Signals
Tests should cover missing files, upward directory discovery, malformed/empty YAML, and exact lookup. Build depends on LLVM Support and symbol YAML traits.
