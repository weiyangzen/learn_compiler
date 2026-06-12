# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSSet.cpp

## Purpose
This file implements summaries and synthetic children for Foundation and CoreFoundation set classes. It reports element counts and exposes each set element as an indexed Objective-C object child.

## Important APIs/data structures
The exported APIs are `NSSet_Additionals::GetAdditionalSummaries`, `NSSet_Additionals::GetAdditionalSynthetics`, `NSSetSummaryProvider<cf_style>`, and `NSSetSyntheticFrontEndCreator`. Important front ends include `NSSetISyntheticFrontEnd`, `NSCFSetSyntheticFrontEnd`, and `GenericNSSetMSyntheticFrontEnd`. Versioned mutable layout namespaces include `Foundation1300`, `Foundation1428`, and `Foundation1437`.

## Control flow
The summary provider validates the ObjC runtime descriptor, switches on set class names, reads counts from private fields, masks flag bits for immutable/older mutable sets, uses Foundation 1437 helpers for newer mutable sets, and delegates CF-backed sets to `CFBasicHash`. The synthetic creator selects immutable, mutable versioned, or CF-backed front ends, with additional synthetic fallback for registered class names. Synthetic front ends read descriptors on `Update`, scan object pointer arrays while skipping null slots, cache element descriptors, and create `id` value objects from raw pointer data.

## Dependencies
The file depends on `NSSet.h`, `CFBasicHash.h`, Apple ObjC runtime Foundation versioning, Clang type helpers for Objective-C `id`, LLDB process memory/data utilities, language prefix/suffix support, and `FormattersHelpers`.

## Integration points
The header declares summary and synthetic creator APIs plus additional formatter registries. `NSCFSetSyntheticFrontEnd` shares `CFBasicHash` with dictionary support. Generated children integrate with LLDB variable display as `[idx]` object values.

## Risks
The formatter is private-layout-sensitive across Foundation versions. Sparse table scanning depends on accurate used counts; corrupt counts can cause failed reads. The mutable set implementation has separate descriptor orders for Foundation 1300, 1428, and 1437. Unsupported class names require external registration or return false/null.

## Test/build signals
Tests should cover immutable, ordered immutable, mutable across Foundation versions, CF-backed sets, additional formatter fallback, empty sets, sparse tables with null slots, and 32-bit/64-bit pointer sizes. Build signal is ObjC plugin compilation; runtime signal is correct set summaries and child elements.
