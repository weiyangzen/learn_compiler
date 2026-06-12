# Research: sources/llvm-project/lldb/examples/synthetic/gnu_libstdcpp.py

## Purpose
This module implements LLDB synthetic children and summaries for GNU libstdc++ containers and vocabulary types. It makes standard-library values inspectable by traversing implementation-specific nodes and storage fields.

## Important APIs and Data Structures
Major providers include `StdOptionalSynthProvider`, `StdUnorderedMapSynthProvider`, `AbstractListSynthProvider`, `StdForwardListSynthProvider`, `StdListSynthProvider`, `StdVectorSynthProvider`, `StdMapLikeSynthProvider`, `StdDequeSynthProvider`, and `VariantSynthProvider`. Summary helpers include `ForwardListSummaryProvider` and `StdOptionalSummaryProvider`. Providers follow the LLDB protocol with `update`, `num_children`, `get_child_index`, `get_child_at_index`, and `has_children`.

## Control Flow
Each provider reads libstdc++ private fields in `update`, computes cached node pointers, element types, sizes, and implementation-specific offsets, then services LLDB child queries lazily. Sequence containers compute element counts and pointer arithmetic; list/map providers traverse linked or tree nodes with loop/cap guards; variant/optional providers expose active payloads only when present.

## Dependencies
The module imports `lldb.formatters.Logger` and relies on LLDB `SBValue`, `SBType`, pointer arithmetic, synthetic child creation, target child-display caps, and GNU libstdc++ layout conventions.

## Integration Points
It is part of LLDB's examples for C++ standard-library formatters. Type category registration is typically performed by LLDB formatter setup code, and the providers map to libstdc++ `std::vector`, `std::list`, `std::forward_list`, map-like containers, deque, optional, unordered containers, and variant.

## Risks
The code is tightly coupled to libstdc++ private layouts, which vary by version, ABI switch, debug mode, and target architecture. Tree/list traversal can loop on corrupted data, so caps and validation are important. Incorrect payload offset calculations can expose wrong values while still looking plausible.

## Test/Build Signals
Validation should inspect empty and populated containers for each supported type, with debug and release libstdc++ layouts where possible. Useful signals include correct child counts, stable indexing, no infinite traversal on corrupt containers, and successful import under LLDB's Python environment.
