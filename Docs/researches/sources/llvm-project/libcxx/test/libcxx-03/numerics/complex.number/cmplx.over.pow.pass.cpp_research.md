# Research: sources/llvm-project/libcxx/test/libcxx-03/numerics/complex.number/cmplx.over.pow.pass.cpp

## Purpose
This file checks extra `std::pow` complex overloads select promoted floating result types without accepting non-floating complex instantiations accidentally. It belongs to the numeric library internals portion of the requested subset.

Source intent cues:
- <complex>
- template<class T, class U> complex<__promote_t<T, U>> pow(const complex<T>&, const U&);
- template<class T, class U> complex<__promote_t<T, U>> pow(const complex<T>&, const complex<U>&);
- template<class T, class U> complex<__promote_t<T, U>> pow(const T&, const complex<U>&);
- Test that these additional overloads are free from catching std::complex<non-floating-point>,
- which is expected by several 3rd party libraries, see https://llvm.org/PR109858.

## Important APIs/Data Structures
- standard API references: `std::complex`, `std::enable_if`, `std::is_same`, `std::is_floating_point`, `std::pow`.
- libc++ internal names: `__promote_t`.
- local test types/classes: `usr_tag`.
- local functions/helpers: `pow`, `main`, `assert`.

Observed includes:
- `cassert`
- `cmath`
- `complex`
- `type_traits`
- `test_macros.h`

## Control Flow
Runtime control enters `main`, then local helper functions such as `pow`, `main`, `assert` build representative values and rely on assertions/static assertions to pin the expected behavior.

## Dependencies
Included headers/local helpers: `cassert`, `cmath`, `complex`, `type_traits`, `test_macros.h`.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with the libc++ lit suite for numeric library internals; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- the main risk is silent semantic drift if assertions do not cover all edge cases around this focused regression.

## Test/Build Signals
This is a runtime pass test: success means the executable returns normally and all assertions hold. Assertion/static assertion count observed in the source: `18`.

Lit/source directives:
- No file-local lit directives.
