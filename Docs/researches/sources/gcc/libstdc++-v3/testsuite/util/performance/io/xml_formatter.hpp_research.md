# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/io/xml_formatter.hpp

## Purpose
Provides small XML formatter adapters used by PBDS performance tests to emit axis labels and per-result datapoints to standard output.

## Important APIs/Data Structures
- `xml_test_performance_formatter` derives from `xml_test_formatter` and writes `<x_name>` and `<y_name>` tags in its constructor.
- `xml_result_set_performance_formatter` derives from `xml_result_set_formatter`.
- `add_res(size_t x, double y)` formats a single `<result>` element with `x` and `y` attributes.

## Control Flow
- Construction of the formatter has side effects immediately: the constructors write metadata tags to `std::cout`.
- Each benchmark step calls `add_res`, which converts `x` to `unsigned long`, builds an XML string via `make_xml_tag`, and writes it to `std::cout`.
- There is no buffering or file abstraction in this layer.

## Dependencies
- `<io/xml_test_formatter.hpp>` for the base formatter classes and XML-tag helpers.
- `<string>` and `<iostream>`.

## Integration Points
- Used by timing and regression benchmark drivers throughout the PBDS testsuite.
- Assumes the surrounding harness has already established the correct XML document framing through the base formatter classes.
- Couples the benchmark code directly to `std::cout`, so callers do not pass streams explicitly.

## Risks
- Constructor side effects make formatter lifetime part of the output protocol; accidental temporary objects would still emit tags.
- `size_t` is narrowed to `unsigned long` in `add_res`, which can truncate on platforms where `size_t` is wider.
- Because it always writes to `std::cout`, concurrent tests would interleave output unless externally serialized.

## Test/Build Signals
- This header is pure infrastructure; build success requires `xml_test_formatter.hpp` to provide the expected base classes and helper functions.
- Runtime correctness is visible as well-formed XML rather than through assertions.
- The absence of destructors or explicit close operations suggests the base formatter hierarchy owns document framing.
