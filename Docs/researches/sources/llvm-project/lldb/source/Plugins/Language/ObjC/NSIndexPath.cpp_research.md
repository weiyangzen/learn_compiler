# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSIndexPath.cpp

## Purpose
This file implements synthetic children for `NSIndexPath`. It exposes each index component as an indexed LLDB child, supporting both tagged-pointer inline payloads and normal objects with `_indexes` and `_length` ivars.

## Important APIs/data structures
The exported function is `NSIndexPathSyntheticFrontEndCreator`. The local `NSIndexPathSyntheticFrontEnd` owns an `Impl` union that switches between `InlinedIndexes` and `OutsourcedIndexes`. Helper constants `PACKED_INDEX_SHIFT_64` and `PACKED_INDEX_SHIFT_32` decode packed 13-bit index fields in tagged payloads.

## Control flow
`Update` clears state, gets pointer-sized integer type from the scratch Clang type system, gets the ObjC runtime descriptor, and first tries `GetTaggedPointerInfo`. Tagged values store indexes in payload and use inline decoding. Non-tagged values scan ivars for `_indexes` and `_length`, create a synthetic `_indexes` pointer child, read length, and switch to outsourced mode. `CalculateNumChildren` asks the active implementation for count, and `GetChildAtIndex` creates scalar children for inline values or array members for outsourced values.

## Dependencies
The file depends on `Cocoa.h`, ObjC runtime descriptors, `TypeSystemClang`, LLDB process/target/value object APIs, `TypeSynthetic`, and `FormattersHelpers`.

## Integration points
The creator is declared in `Cocoa.h` and registered by the ObjC formatter plugin. The synthetic children follow LLDB indexed child naming and use target pointer-sized unsigned integer types for component values.

## Risks
Tagged-pointer decoding assumes Foundation's packed payload layout and fixed 13-bit index fields. Non-tagged decoding depends on runtime ivar metadata exposing `_indexes` and `_length`. The implementation union requires manual clearing according to active mode; incorrect mode handling could leave stale data. Missing scratch type systems or descriptors cause no children.

## Test/build signals
Tests should cover tagged 32-bit and 64-bit payload shapes, outsourced index paths, invalid indexes beyond count, missing ivars, and child scalar values. Build signal is ObjC plugin compilation; runtime signal is correct component count and `[idx]` children for NSIndexPath values.
