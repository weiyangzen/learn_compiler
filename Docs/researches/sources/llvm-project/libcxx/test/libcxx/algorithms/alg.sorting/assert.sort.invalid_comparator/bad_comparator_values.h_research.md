# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.sorting/assert.sort.invalid_comparator/bad_comparator_values.h

## Purpose
This header provides fixed comparison-result matrices used to reproduce invalid-comparator behavior in sorting hardening tests.

## Important APIs/Data Structures
It defines include guards and two `inline constexpr std::string_view` constants: `NTH_ELEMENT_DATA` and `SORT_DATA`. Each constant is a newline-separated table of `left right result` triples. The values encode deliberately non-strict-weak-ordering comparison outcomes for indices used by the test fixtures.

## Control Flow
There is no runtime control flow in this header. Consumers parse the string tables into lookup maps and use them as comparator answers during algorithm execution.

## Dependencies
The only standard dependency is `<string_view>`. The header is consumed by the invalid-comparator sort tests and their utility header.

## Integration Points
The data integrates with `ComparisonResults` in `invalid_comparator_utilities.h`, which converts the text tables into `std::map<std::size_t, std::map<std::size_t, bool>>` and exposes `compare`.

## Risks
The data is large and manually significant: a malformed row, missing pair, or changed matrix size can invalidate the reproduced failure mode. Because algorithms may change their comparison sequence, the matrix may need adjustment while preserving the strict-weak-ordering violation.

## Test/Build Signals
The header itself does not build independently, but successful invalid-comparator tests show the data parses completely and still triggers the intended hardening assertions.
