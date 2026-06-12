# Research: sources/llvm-project/libcxx/include/__utility/rel_ops.h

## Purpose
Provides deprecated `std::rel_ops` relational operator templates.

## Important APIs/Data Structures
Inside `std::rel_ops`, templates synthesize `!=` from `==`, `>` from reversed `<`, `<=` from not greater, and `>=` from not less, all deprecated in C++20.

## Control Flow
Each operator forwards to the minimal required existing comparison on the operands.

## Dependencies
Only includes `__config`.

## Integration Points
Legacy public `<utility>` namespace for code using `using namespace std::rel_ops`.

## Risks
Unqualified operator templates can create surprising overload candidates, which is why the facility is deprecated. It must remain gated/deprecated according to standard mode.

## Test/Build Signals
Compile tests should cover synthesized operators, deprecation annotations, namespace lookup, and C++20 warning behavior.
