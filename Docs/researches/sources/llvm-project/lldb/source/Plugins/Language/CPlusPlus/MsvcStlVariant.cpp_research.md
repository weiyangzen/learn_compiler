# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlVariant.cpp

## Purpose
This file implements summary and synthetic child support for MSVC STL `std::variant`. It identifies the active alternative from `_Which`, reports the active type, and exposes the active value as a single synthetic child named `Value`.

## Important APIs/data structures
The exported hooks are `IsMsvcStlVariant`, `MsvcStlVariantSummaryProvider`, and `MsvcStlVariantSyntheticFrontEndCreator`. Helper functions include `GetIndexValue`, `GetNthStorage`, `GetStorageMember`, `GetHead`, and `GetTail`. The local `VariantFrontEnd` derives from `SyntheticChildrenFrontEnd` and exposes either zero children for valueless variants or one child for the active alternative.

## Control flow
Detection checks for `_Which` on the non-synthetic value. The summary reads `_Which`; negative values print `No Value`. For nonnegative indexes, `GetNthStorage` finds the parent that owns `_Which`, descends into the variant storage base, then follows `_Tail` links until the selected alternative storage is reached. The summary determines the active type from template argument 1 of the storage type, falling back to `_Head` compiler type for PDB cases where template arguments are unavailable. The synthetic front end exposes `_Head` from the selected storage as `Value`.

## Dependencies
The implementation depends on `MsvcStl.h`, LLDB `CompilerType`, `ValueObject`, and the MSVC variant storage layout using `_Which`, `_Head`, `_Tail`, and nested `_Variant_storage` bases. It includes fallback logic for differences between DWARF and PDB debug information.

## Integration points
The formatter is registered with the C++ MSVC STL formatter set. The summary contributes type-level display text, while the synthetic front end allows users to expand the active alternative as a normal LLDB child.

## Risks
Layout sensitivity is high. Changes to MSVC variant internals, missing template arguments, missing `_Which`, or invalid `_Tail` traversal produce no summary or child. The summary reports only the active type, not the active value. Valueless-by-exception variants appear with zero synthetic children.

## Test/build signals
Tests should include active alternatives at index 0 and later indexes, valueless/negative `_Which`, PDB and DWARF debug info, and alternatives with typedef storage types. Build signal is plugin compilation; runtime signal is correct `Active Type = ...` summary and `Value` child.
