# Research: sources/gcc/libstdc++-v3/include/bits/predefined_ops.h

## Purpose
This header provides internal predicate and adaptor utilities used by libstdc++ algorithms. It replaces deprecated binder/negator helpers with lightweight wrappers that preserve old algorithm implementation patterns without exposing a large public API surface.

## Important APIs/Data Structures
- Namespace `__gnu_cxx::__ops` is the container for all helpers.
- `equal_to` and `less` are typedefs to `std::equal_to<void>` and `std::less<void>`, ensuring transparent comparator support even if the standard feature-test macro is absent.
- `__by_ref_or_value_fn<_Fn>` chooses whether a function object should be stored by value or by reference. Empty and scalar callables are stored by value in C++11-and-later code; heavier function objects are stored by reference.
- `_Comp_with_val<_Func, _Value, _Val_2nd>` is the C++11-and-later generic binder. It stores a callable plus a bound value and invokes either `f(arg, val)` or `f(val, arg)` depending on which argument position is bound.
- `_Unary_negate<_Func>` wraps a predicate and returns the boolean negation of its result.
- `bind1st`, `bind2nd`, `not1`, and `__equal_to` are convenience factories used by algorithm internals.
- C++98-compatible alternate implementations exist with slightly different type plumbing and a distinct `_Unary_negate_1` name to satisfy ODR constraints.

## Control Flow
- Factory functions take lvalue references deliberately, so the wrappers never capture a dangling reference to a temporary callable.
- Wrapper invocation is straightforward: `_Comp_with_val` calls the stored predicate with one bound operand and one runtime operand, while `_Unary_negate` calls the stored predicate and negates the result.
- In C++11-and-later code, `if constexpr` chooses the operand order at compile time inside `_Comp_with_val::operator()`.
- `__equal_to(val)` is just a specialized `bind2nd(equal_to(), val)` shortcut used where algorithms need an equality test against a fixed value.

## Dependencies
- `<bits/stl_function.h>` provides the transparent `less<void>` and `equal_to<void>` base function objects.
- `<type_traits>` or `<ext/type_traits.h>` provide emptiness/scalar checks and conditional type selection, depending on language mode.
- The header is intentionally small and algorithm-focused, avoiding heavier functional machinery.

## Integration Points
- Internal algorithm code can use these wrappers instead of public deprecated adaptors while keeping familiar binding patterns.
- Transparent comparators make the helpers useful in heterogeneous comparison contexts across sorting, searching, and partitioning internals.
- Dual C++98/C++11 implementations preserve compatibility with different libstdc++ dialect modes.

## Risks
- The wrappers treat all inputs as lvalues and do not perfect-forward. That is an intentional simplification, but it means they are not drop-in substitutes for fully modern forwarding call wrappers.
- Storing large function objects by reference avoids copies but makes lifetime assumptions explicit; callers must ensure the referenced callable outlives the wrapper.
- The coexistence of pre-C++11 and C++11+ implementations raises maintenance risk if behavior diverges subtly between dialect modes.

## Test/Build Signals
- Build behavior depends on `__cplusplus` mode, with materially different implementations on either side of C++11.
- Useful verification includes comparator binding order, negation semantics, storage-by-reference for stateful callables, and use with transparent comparators in algorithm contexts.
- The explicit note that these utilities replace deprecated binders is a signal that regression tests should cover older algorithm code paths that historically relied on `bind1st`, `bind2nd`, and `not1`.
