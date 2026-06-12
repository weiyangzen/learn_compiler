# Research: sources/gperf/src/keyword-list.cc

## Purpose
`keyword-list.cc` implements the small linked-list utilities used to hold keywords during parsing and search preparation. It provides construction, shallow copying, deletion of list nodes, and an in-place mergesort for list ordering.

## Important APIs/Data Structures
The central template is `Keyword_List<KT>`, with `_car` and `_cdr` members defined in the header.
The major free functions are `copy_list`, `delete_list`, and `mergesort_list`.
A local `merge` helper combines two sorted lists using a provided comparison function.

## Control Flow
`copy_list` walks the input list, allocates new list nodes, and reuses the original keyword pointers.
`delete_list` destroys only the list nodes, leaving the keyword elements untouched.
`mergesort_list` uses fast/slow traversal to split the list into two halves, recursively sorts both, and then merges them. The implementation is intentionally not stable, as noted in comments, because of the `list2 = list1; list1 = *resultp;` swap trick inside `merge`.
The file ends with explicit template instantiations for `KeywordExt`.

## Dependencies
It includes `config.h`, `keyword-list.h`, and `<stddef.h>`. The code is otherwise self-contained and template-based.

## Integration Points
`main.cc` ultimately calls `delete_list(list)` after cleaning up keyword payloads.
Any search or preprocessing phase that needs reordered keywords can rely on `mergesort_list` without taking ownership of the keyword objects themselves.

## Risks
Because `copy_list` and `delete_list` are shallow with respect to the keyword payloads, callers must keep ownership rules straight to avoid leaks or double frees.
The non-stable sort can change the relative order of equal elements, which matters if later logic implicitly relies on input order.

## Test/Build Signals
Correct preservation of payload pointers across copy/delete operations is the local structural signal.
Sorting tests need to account for the explicitly unstable behavior rather than asserting original order for equal keys.
