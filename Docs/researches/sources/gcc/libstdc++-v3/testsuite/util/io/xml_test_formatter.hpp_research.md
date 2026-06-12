# Research: sources/gcc/libstdc++-v3/testsuite/util/io/xml_test_formatter.hpp

## Purpose
This header defines RAII-style formatters that bracket PBDS test output in simple XML wrappers.

## Important APIs/Data Structures
- `xml_test_formatter` writes the XML prolog and `<test>` start tag in its constructor and closes `</test>` in its destructor.
- `xml_result_set_formatter` opens a `<cntnr>` element with a `name` attribute and nested `<desc>` tag, and closes it in the destructor.

## Control Flow
- The formatters rely on constructor side effects to start XML scopes and destructor side effects to close them.

## Dependencies
- Includes `<string>`, `<iostream>`, and `<io/xml.hpp>`.

## Integration Points
- Intended for use by PBDS tests/benchmarks that stream XML directly to `std::cout`.
- `xml_result_set_performance_formatter` used elsewhere is conceptually layered on the same output style.

## Risks
- Because output is performed in destructors, premature termination can leave malformed XML.
- The code assumes single-threaded, sequential writes to `std::cout`.

## Test/Build Signals
- No standalone tests.
- Human-readable XML structure in benchmark/test output is the main validation signal.
