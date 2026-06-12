# Research: sources/llvm-project/libcxx/include/__ranges/to.h

## Purpose
Implements C++23 `std::ranges::to`, converting input ranges into containers or container template specializations.

## Important APIs/Data Structures
Key helpers include `__reservable_container`, `__container_appendable`, `__try_non_recursive_conversion`, `__constructible_from_iter_pair`, `__minimal_input_iterator`, and `_Deducer` for template-template container deduction.

## Control Flow
For explicit container types, `to` first validates cv/class constraints, then tries direct construction from range, `from_range` construction, iterator-pair construction, and default construction plus append with optional reserve. If the target value type is itself a range and references are nested input ranges, it recursively converts elements. Template-template overloads deduce the concrete container type before delegating.

## Dependencies
Uses range concepts/access/size, `from_range`, `ref_view`, `transform_view`, range adaptor closure, container construction concepts, class/cv traits, and iterator traits.

## Integration Points
Provides both function-call conversion and pipeable adaptor closures: `range | ranges::to<Container>()` and `range | ranges::to<Template>()`.

## Risks
Dispatch order is standard-mandated and can change overload resolution. Append fallback must choose the first supported operation among `emplace_back`, `push_back`, `emplace(end, ...)`, and `insert(end, ...)`. Recursive conversion must avoid consuming the source incorrectly, hence `ref_view(__range)`.

## Test/Build Signals
Available only in C++23 and later. Tests should cover direct/from_range/iterator-pair/append paths, reserve behavior, nested ranges, template-template deduction, static assertion diagnostics, pipe syntax, and non-view target rejection.
