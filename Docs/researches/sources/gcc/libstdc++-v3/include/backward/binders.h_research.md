# Research: sources/gcc/libstdc++-v3/include/backward/binders.h

## Purpose
`backward/binders.h` retains the old STL binder adaptors `binder1st`, `binder2nd`, `bind1st`, and `bind2nd` for source compatibility. These adaptors predate `std::bind` and lambdas, and they let binary functors be partially applied by storing one operand for later unary invocation.

## Important APIs and data structures
- `std::binder1st<_Operation>` and `std::binder2nd<_Operation>`.
- Factory helpers `bind1st(const _Operation&, const _Tp&)` and `bind2nd(const _Operation&, const _Tp&)`.
- Stored state per binder: the wrapped functor `op` and one bound value (`value`).
- Inherited legacy base class: `unary_function<...>`.
- Overloaded `operator()` for const and non-const argument references, covering defect resolution 109.

## Control flow
Each binder class stores a binary functor plus one fixed operand. `binder1st::operator()` forwards calls as `op(value, x)`, while `binder2nd::operator()` forwards as `op(x, value)`. The factory functions infer the operation’s argument typedefs, cast the bound value to the proper `first_argument_type` or `second_argument_type`, and return the corresponding binder object.

The file wraps all declarations in a GCC diagnostic suppression region so its own deprecated constructs do not warn internally, while the exported entities are marked with `_GLIBCXX11_DEPRECATED_SUGGEST("std::bind")`. There is no dynamic allocation or complex state machine; the control path is entirely template instantiation plus a thin forwarding call at runtime.

## Dependencies
- Relies on declarations from surrounding functional headers, especially `unary_function` and the functor argument/result typedef conventions used by pre-C++11 adaptors.
- Uses libstdc++ namespace-version and deprecation macros from the broader standard library headers that include it.
- Installed as a backward header and normally reached through `<functional>`.

## Integration points
- Preserves old algorithm-call idioms that expect `bind1st`/`bind2nd` temporary adaptors.
- Connects directly to the migration guidance in `backward_warning.h`, which points users toward `std::bind`.
- Coexists with modern functional machinery by remaining a compatibility-only layer rather than core implementation.

## Risks
- The design depends on legacy functor typedefs (`first_argument_type`, `second_argument_type`, `result_type`), which many modern callables do not provide.
- It encourages pre-C++11 adaptor style and can complicate overload resolution compared with lambdas or `std::bind`.
- Deprecation suppression inside the header prevents noise internally, but downstream user code still carries obsolete semantics.

## Test/build signals
- The explicit deprecation annotations and defect-note comments indicate the file is retained to satisfy compatibility tests rather than as preferred API.
- Dual `operator()` overloads for mutable and const arguments are a targeted signal that regression tests likely cover non-const sequence element use cases from the old STL defect report.
