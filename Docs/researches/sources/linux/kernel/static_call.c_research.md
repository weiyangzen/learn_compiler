# Research: sources/linux/kernel/static_call.c

## Purpose
`static_call.c` provides the default `__static_call_return0()` helper used by static-call infrastructure when a call target should behave like a function returning zero.

## Important APIs/data structures
- `long __static_call_return0(void)` returns `0`.
- `EXPORT_SYMBOL_GPL(__static_call_return0)` makes the helper available to GPL modules.

## Control flow
There is no branching or state. Callers enter the helper and receive zero.

## Dependencies
The file includes `linux/static_call.h` for the static-call interface and export annotations.

## Integration points
Static-call keys and trampolines can use this function as a safe default target. It pairs with the broader patching and initialization machinery in `static_call_inline.c`.

## Risks
The helper is intentionally minimal. The main risk is ABI or type misuse by callers: it returns `long`, so static-call sites using incompatible function signatures must rely on the static-call framework's typing rather than this raw symbol.

## Test/build signals
Successful builds that enable static-call support should compile this unit and export the symbol. Runtime behavior is trivial and generally verified indirectly through static-call users or selftests.
