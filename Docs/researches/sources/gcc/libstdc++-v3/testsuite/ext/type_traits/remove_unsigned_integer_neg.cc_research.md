# Research: sources/gcc/libstdc++-v3/testsuite/ext/type_traits/remove_unsigned_integer_neg.cc

## Purpose
- This is a negative compile-time test for the legacy `__gnu_cxx` unsigned-type transformation traits, verifying that the extension accepts supported types and rejects unsupported ones with diagnostics.

## Important APIs/Data Structures
- legacy `__gnu_cxx` unsigned-transformation traits
- local test entry points/functions: `main`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Negative variants instantiate helper templates with disallowed types and depend on expected diagnostics in `dg-error` directives to mark success.

## Dependencies
- Direct headers: `ext/type_traits.h`, `tr1/type_traits`
- Harness directives: `// { dg-do compile }`; `check_remove_unsigned<bool>();  // { dg-error "required from" }`; `check_remove_unsigned<wchar_t>();  // { dg-error "required from" }`; `// { dg-error "invalid use of incomplete" "" { target *-*-* } 28 }`; `// { dg-error "declaration of" "" { target *-*-* } 148 }`; `// { dg-error "declaration of" "" { target *-*-* } 151 }`

## Integration Points
- Covers legacy extension traits that predate standard equivalents and can still affect ABI- or extension-compatibility expectations.

## Risks
- Negative tests are brittle against diagnostic wording and template instantiation details, even when the underlying rejection behavior stays correct.

## Test/Build Signals
- Primary mode: `// { dg-do compile }`
- Expected diagnostics are part of the pass criteria via `dg-error` directives.
