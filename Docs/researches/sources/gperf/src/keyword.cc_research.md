# Research: sources/gperf/src/keyword.cc

## Purpose
`keyword.cc` implements the parts of the keyword representation that depend on selected character positions and on explicit template instantiation of the keyword factory abstraction.

## Important APIs/Data Structures
The key runtime type is `KeywordExt`, declared in `keyword.h`.
Implemented methods include `init_selchars_low`, `init_selchars_tuple`, `init_selchars_multiset`, and `delete_selchars`.
The file also defines a local `sort_char_set` helper, the global `empty_string`, and out-of-line constructors/destructor stubs plus explicit template instantiation support through `keyword.icc` and `template class Keyword_Factory<KeywordExt>`.

## Control Flow
`init_selchars_low` iterates over a `Positions` iterator, extracts the relevant input characters for the current keyword, optionally applies `alpha_inc` and `alpha_unify` transformations, stores them in a freshly allocated array, and records `_selchars`/`_selchars_length`.
`init_selchars_tuple` preserves the original position order, while `init_selchars_multiset` sorts the resulting character multiset with `sort_char_set`.
`delete_selchars` releases the allocated selected-character array.

## Dependencies
The file includes `config.h`, `keyword.h`, standard C headers, and `positions.h`. It depends on `PositionIterator`, `Positions::LASTCHAR`, and the `keyword.icc` inline definitions for constructors and small methods.

## Integration Points
`hash-table.cc` consumes `_selchars` and `_selchars_length` as the signature for duplicate detection.
`input.cc` and `main.cc` depend on `Keyword_Factory<KeywordExt>` being explicitly instantiated here so the parser can create concrete keyword objects without link errors.
The case-folding and permutation-support arrays passed into the init methods connect this file to the search logic that chooses key positions and alphabet mappings.

## Risks
Correctness depends on the `Positions` iterator never yielding out-of-range indices except for the explicit `LASTCHAR` sentinel.
Memory ownership for `_selchars` is manual and later reclaimed in `main.cc`, so leaks or double frees are possible if lifecycle assumptions change.
Sorting selected characters into a multiset intentionally discards original order, which is appropriate for some duplicate checks but not for all analyses.

## Test/Build Signals
The tuple-vs-multiset split and the optional `alpha_unify`/`alpha_inc` transforms are the main behavioral signals to validate.
Successful explicit instantiation of `Keyword_Factory<KeywordExt>` is also a build-time signal that the parser and main driver remain linked correctly.
