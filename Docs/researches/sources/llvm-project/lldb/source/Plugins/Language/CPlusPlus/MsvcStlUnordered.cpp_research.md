# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlUnordered.cpp

## Purpose
This file provides a thin synthetic children adapter for MSVC STL unordered containers. MSVC unordered maps and sets keep their elements in an internal list, so this formatter forwards child enumeration to the `_List` synthetic value.

## Important APIs/data structures
The exported hooks are `IsMsvcStlUnordered` and `MsvcStlUnorderedSyntheticFrontEndCreator`. The local `UnorderedFrontEnd` derives from `SyntheticChildrenFrontEnd` and stores `m_list_sp`, a synthetic value for the container's `_List` member.

## Control flow
Construction calls `Update`. `Update` clears `m_list_sp`, reads `_List` from the backend, and stores `_List->GetSyntheticValue()` when available. `CalculateNumChildren`, `GetChildAtIndex`, and `GetIndexOfChildWithName` delegate directly to `m_list_sp`. Detection checks the non-synthetic value for a `_List` member.

## Dependencies
The formatter depends on `MsvcStl.h`, `TypeSynthetic`, `ValueObject`, and the existence of a working MSVC STL list formatter for `_List`. It does not inspect hash buckets, load factors, or table internals directly.

## Integration points
This adapter integrates unordered containers with the already-implemented MSVC list synthetic provider. It lets unordered containers expose logical elements in list order through the LLDB synthetic children API without duplicating list traversal code.

## Risks
All meaningful behavior depends on `_List` layout and on the list synthetic value being available. If `_List` is missing, renamed, or not recognized by the list formatter, unordered containers appear childless or error out. The order exposed is internal list order, not bucket order or sorted order.

## Test/build signals
Tests should cover unordered set/map with zero, one, and many elements, `GetIndexOfChildWithName("[n]")`, and failure when `_List` is absent. Build signal is successful compilation into the C++ language plugin; runtime signal is that unordered containers display the same element count and children as their internal list.
