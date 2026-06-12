# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/rand/xml_formatter.hpp

## Purpose
Defines XML formatter helpers for PBDS random-regression tests, including metadata output for test parameters and a result-set wrapper that opens/closes a progress section.

## Important APIs/Data Structures
- `xml_test_rand_regression_formatter` has overloaded constructors for associative and priority-queue parameter sets.
- Each constructor prints seed/count/probability tags directly to `std::cout`.
- `xml_result_set_regression_formatter` derives from `xml_result_set_formatter`, opens a `<progress>` section in its constructor, and closes it in its destructor.

## Control Flow
- Metadata emission happens eagerly when formatter objects are constructed.
- The result-set formatter constructor writes a start tag and delimiter for `progress`.
- Destruction writes the matching end tag, making object lifetime part of the XML structure.

## Dependencies
- `<io/xml_test_formatter.hpp>` for base formatter types and low-level XML helper functions.
- `<string>` and `<iostream>`.

## Integration Points
- Used by both associative and priority-queue random-regression drivers when `disp` is enabled.
- The destructor-based closing tag suggests these formatters are intended to be stack objects scoped around an entire test run or progress-reporting section.
- Parameter schemas differ slightly between associative and priority-queue runs because only the latter has `dp` for modify probability.

## Risks
- The output protocol relies on construction/destruction ordering; premature destruction or object copying could corrupt the XML stream.
- As with the performance formatter, all writes go to `std::cout`, so output interleaving is possible in concurrent runs.
- There is no validation that the produced XML is balanced beyond RAII discipline.

## Test/Build Signals
- Runtime success is observable as structured XML output, especially correctly nested `<progress>` tags.
- Build success depends on the base formatter API from `xml_test_formatter.hpp`.
- This file is infrastructure-only and has no assertions of its own.
