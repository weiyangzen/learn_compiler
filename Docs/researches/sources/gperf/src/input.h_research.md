# Research: sources/gperf/src/input.h

## Purpose
`input.h` declares the templated input parser abstraction used by gperf to turn an input stream into a keyword list plus auxiliary code-generation metadata.

## Important APIs/Data Structures
The main type is `template <class KT> class Input`.
Its public API is small: constructor, destructor, and `read_input()`.
The class intentionally exposes many parsed fields publicly after parsing, including raw input storage, verbatim declaration/code spans, struct declaration metadata, the keyword list head, and the `_charset_dependent` flag.

## Control Flow
The header itself contains no logic, but its shape reveals the lifecycle: construct with a `FILE*` and `Keyword_Factory<KT>*`, call `read_input()`, then consume the parsed public fields until destruction frees the owned backing storage.

## Dependencies
The file includes `<stdio.h>` and `keyword-list.h`. It depends on the `Keyword_Factory` abstraction declared in `keyword.h` through the included list header chain.

## Integration Points
`main.cc` uses `Input<KeywordExt>` directly and reads many of its public data members when constructing `Search` and `Output`.
The template design allows the parser to remain generic over the concrete keyword type while still returning a list structure compatible with downstream phases.

## Risks
The class deliberately exposes internal state for downstream convenience, which weakens encapsulation and makes consumers sensitive to representation changes.
Ownership is split: the parser owns the raw input buffer and synthesized declaration strings, while the keyword objects and list nodes are destroyed later in `main.cc`.

## Test/Build Signals
Successful instantiation with the concrete `KeywordExt` type is the direct build signal.
The richness of the exposed fields signals that parser tests need to validate metadata as well as the keyword list itself.
