# Research: sources/gperf/src/keyword-list.h

## Purpose
`keyword-list.h` declares the lightweight linked-list template used throughout gperf’s keyword-processing stages.

## Important APIs/Data Structures
`template <class KT> class Keyword_List` stores a single element pointer `_car` and a next-node pointer `_cdr`.
The public interface exposes the constructor, `first()`, and `rest()`.
The header also declares the companion utility templates `copy_list`, `delete_list`, and `mergesort_list`, and introduces `typedef Keyword_List<KeywordExt> KeywordExt_List`.

## Control Flow
The header itself has no runtime logic beyond the optional inclusion of inline definitions from `keyword-list.icc` when optimization is enabled.

## Dependencies
It includes `keyword.h` to gain access to `KeywordExt` and the base keyword types.

## Integration Points
`input.cc` builds `Keyword_List<KT>` instances while parsing input.
`main.cc` and later algorithm stages consume the `KeywordExt_List` alias directly.
`keyword-list.cc` provides the compiled implementations and explicit instantiations.

## Risks
The list is intentionally minimal and ownership-neutral, so memory-management discipline is external.
Any consumer that assumes random access or stable ordering semantics would be relying on properties this abstraction does not provide.

## Test/Build Signals
Successful template instantiation for `KeywordExt` is the direct build signal.
Because the type is foundational but simple, most meaningful verification occurs through the parser and search stages that build and reorder these lists.
