# Research: sources/llvm-project/libcxx/include/__type_traits/make_transparent.h

## Purpose
Builds transparent comparator types for associative-container internals when a comparator can be made empty and type-erased for heterogeneous lookup.

## Important APIs/Data Structures
`__make_transparent<Argument, Comparator>::type`, alias `__make_transparent_t`, and overloads of `__as_transparent` either return the original comparator reference or synthesize an empty transparent comparator type.

## Control Flow
SFINAE selects the conversion path based on comparator emptiness and type compatibility. Existing comparator references are reused when the comparator already matches the requested argument type.

## Dependencies
Uses `enable_if`, `is_empty`, and `is_same`.

## Integration Points
Used by tree/table internals that want to treat stored comparator types as transparent for key extraction or heterogeneous operations without extra state.

## Risks
Only stateless comparators can be safely synthesized. Stateful comparators must not be discarded, or ordering semantics would change.

## Test/Build Signals
Compile tests should check stateful comparator preservation, empty comparator conversion, and heterogeneous lookup constraints.
