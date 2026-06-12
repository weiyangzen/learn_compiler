# Research: sources/llvm-project/libcxx/include/__utility/priority_tag.h

## Purpose
Provides recursive priority tags for overload selection.

## Important APIs/Data Structures
`__priority_tag<N>` inherits from `__priority_tag<N-1>`; `__priority_tag<0>` is the base.

## Control Flow
Passing a high-priority tag to an overload set lets the compiler select the most specialized viable overload, falling back through base conversions.

## Dependencies
Includes `size_t` and `__config`.

## Integration Points
Used in utilities like key extraction and detection code where preferred overloads should gracefully fall back.

## Risks
Priority depth must stay small to avoid template noise. Overload ambiguity can occur if multiple same-priority candidates are viable.

## Test/Build Signals
Compile tests should validate intended overload selection and fallback ordering through users such as `__try_key_extraction`.
