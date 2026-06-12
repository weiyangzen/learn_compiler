# Research: sources/gcc/libstdc++-v3/src/c++98/compatibility-debug_list.cc

## Purpose
This file serves the same role as `compatibility-debug_list-2.cc`, but for the companion debug-list auxiliary implementation. It emits compatibility symbols by recompiling the shared list helper code inside a special compatibility namespace.

## Important APIs/Data Structures
- `_GLIBCXX_BEGIN_NAMESPACE_COMPAT` and `_GLIBCXX_END_NAMESPACE_COMPAT` are redirected to `namespace __norm`.
- The implementation body is pulled in by `#include "list-aux.cc"`.

## Control Flow
- There is no direct runtime logic here.
- The file operates by macro setup plus inclusion of another translation unit’s implementation content.

## Dependencies
- Depends on `list-aux.cc` and on its use of compatibility namespace macros.
- Participates in the broader C++98 compatibility build path.

## Integration Points
- Preserves debug-list ABI expectations for older libstdc++ consumers.
- Functions as a wrapper translation unit rather than an original implementation.

## Risks
- Inclusion-based compatibility shims can accidentally drift if the included file evolves without preserving old symbol expectations.
- ABI preservation is the primary contract, so regression risk is more about symbol identity than algorithmic behavior.

## Test/Build Signals
- Best validated through ABI/symbol inspection and compatibility tests against older binaries.
- The wrapper’s minimal form indicates that most behavior is inherited from `list-aux.cc`, not redefined here.
