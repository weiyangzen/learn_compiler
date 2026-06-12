# Research: sources/llvm-project/libcxx/src/ryu/README.txt

## Purpose
This README documents the provenance and maintenance policy for the Ryu-derived code under `libcxx/src/ryu`. It explains that the code is based on Ulf Adams's Ryu implementation at a specific upstream revision and adapted for libc++ `std::to_chars`.

## Important APIs/data structures
The file itself defines no APIs or data structures. Its important data is metadata: upstream project URL, upstream revision `59661c3`, adaptation author Stephan T. Lavavej of Microsoft, the target use in `std::to_chars`, and the note that the code was contributed by Microsoft for libc++.

## Control flow
There is no executable control flow. The document establishes a human maintenance flow: preserve the different coding style to minimize local changes relative to upstream and Microsoft-adapted sources.

## Dependencies
The README references the external Ryu upstream repository and the surrounding Ryu source directory, but it has no build-time dependencies. Its relevance depends on nearby conversion implementation files that use Ryu algorithms for floating-point character conversion.

## Integration points
The documented Ryu code integrates with libc++ floating-point `std::to_chars` implementation. The provenance note helps reviewers understand why files in this directory may not follow normal libc++ style and why upstream diffs should remain small.

## Risks
The main risk is maintenance drift: style-only rewrites or broad refactors can make upstream comparison harder and increase the chance of incorrectly porting fixes. The fixed upstream revision should be updated deliberately if the Ryu code is refreshed.

## Test/build signals
Signals are indirect: floating-point `to_chars` conformance tests, shortest-representation tests, round-trip tests, edge cases for NaN/infinity/subnormals, and review checks that Ryu source changes preserve traceability to the documented upstream/adapted code.
