# Research: sources/llvm-project/libcxx/include/__mdspan/mdspan.h

## Purpose
Implements `std::mdspan`, the non-owning multidimensional view over contiguous or strided data.

## Important APIs/Data Structures
Defines `mdspan<ElementType, Extents, LayoutPolicy, AccessorPolicy>` with type aliases, rank/extent observers, constructors from data plus extents/mapping/accessor, converting constructor, indexing operators, C++26 `at`, `size`, `empty`, `swap`, and layout/accessor observers.

## Control Flow
Construction stores a data handle, mapping, and accessor after static compatibility checks. `operator[]` validates multidimensional indices where enabled, maps them to a linear offset, and delegates reference creation to the accessor. Size multiplies extents with overflow assertion, while layout property calls forward to the mapping.

## Dependencies
Depends on mdspan accessors/extents, `addressof`, many type traits, `array`, `span`, `<stdexcept>`, and assertions.

## Integration Points
Central public mdspan type tying together `extents`, layout mappings, and accessor policies. Deduction guides infer extents/mapping/accessor combinations.

## Risks
Template constraints must prevent invalid layout/accessor combinations while preserving standard conversions. Index validation is inconsistent between pack and array/span `operator[]` paths, so tests must guard intended behavior. Size multiplication can overflow if assertions are bypassed.

## Test/Build Signals
Tests should cover construction forms, CTAD, conversion constructors, indexing, accessor use, `at` in C++26, size/empty, swap, layout properties, invalid index assertions, and static assertion diagnostics.
