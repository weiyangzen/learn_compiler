# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSDictionary.cpp

## Purpose
This file implements summaries and synthetic children for Foundation and CoreFoundation dictionary classes. It formats dictionary counts and exposes each logical entry as an LLDB-generated key/value pair object.

## Important APIs/data structures
The exported APIs are `NSDictionary_Additionals` matcher/registry methods, `NSDictionarySummaryProvider<name_entries>`, and `NSDictionarySyntheticFrontEndCreator`. Important front ends are `NSDictionaryISyntheticFrontEnd`, `NSConstantDictionarySyntheticFrontEnd`, `NSCFDictionarySyntheticFrontEnd`, `NSDictionary1SyntheticFrontEnd`, `GenericNSDictionaryMSyntheticFrontEnd`, and `Foundation1100::NSDictionaryMSyntheticFrontEnd`. `GetLLDBNSPairType` creates a scratch `__lldb_autogen_nspair` struct with `id key` and `id value` fields.

## Control flow
The summary provider obtains a non-KVO class descriptor, switches on dictionary class name, reads counts from private fields, masks high flag bits where needed, uses Foundation 1437 size helpers for newer mutable dictionaries, and uses `CFBasicHash` for CF-backed dictionaries. The synthetic creator selects a front end by class name and Foundation version. Synthetic front ends read descriptor memory during `Update`, scan key/value pointer arrays while skipping empty slots, cache descriptors, and lazily create `__lldb_autogen_nspair` value objects named `[idx]`.

## Dependencies
The file depends on `NSDictionary.h`, `CFBasicHash.h`, Apple ObjC runtime descriptors and Foundation versions, Clang scratch type creation, LLDB memory/data utilities, language prefix/suffix formatting, and `FormattersHelpers`. It also uses LLVM error helpers and C++ containers for additional formatter matching.

## Integration points
`NSDictionary.h` declares the formatter API and additional matching registry. `NSCFDictionarySyntheticFrontEnd` and summary support share `CFBasicHash` with set formatters. The generated pair type lets LLDB variable views expand dictionary entries with stable `key` and `value` children.

## Risks
The code is sensitive to many private Foundation layouts and version-specific capacity tables. Scanning sparse hash buffers stops after the expected number of used entries, so corrupt counts can cause long scans or failed memory reads. The single-entry dictionary path reads key/value offsets specially and is easy to regress. The generated scratch pair type must remain compatible with target pointer size and Objective-C `id`.

## Test/build signals
Tests should cover immutable, mutable, frozen, legacy, constant, single-entry, empty, CF-backed, and additional-formatter dictionaries on 32-bit and 64-bit targets. Runtime tests should verify key/value child contents, count summaries, KVO class handling, and Foundation-version dispatch. Build signal is plugin compilation and successful Clang scratch type use.
