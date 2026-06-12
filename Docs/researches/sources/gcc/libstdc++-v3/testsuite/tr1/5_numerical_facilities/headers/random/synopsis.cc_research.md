# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/headers/random/synopsis.cc

## Purpose
This file is a compile-only synopsis audit for `<tr1/random>`. It reproduces the TR1 random synopsis in `namespace std::tr1` and ensures the header exposes the expected class template and class names.

## Important APIs/Data Structures
- Forward declarations are written for `variate_generator`, the engine templates, engine adaptors, `random_device`, and the distribution templates/classes listed by the TR1 synopsis.
- The file intentionally names the full template parameter lists for the configurable engines so mismatches in arity or kind are caught by the compiler.
- No objects are instantiated; the declarations themselves are the API contract being checked.

## Control Flow
- After including `<tr1/random>`, the file opens `namespace std { namespace tr1 { ... } }`.
- Inside that scope it restates the declarations from the standard synopsis as forward declarations.
- Compilation succeeds only if the header already provides compatible declarations.

## Dependencies
- Depends entirely on `<tr1/random>` for the declarations under audit.
- Has no runtime or testsuite helper dependency because the test is satisfied by successful parsing and name matching.

## Integration Points
- Bridges the written TR1 synopsis and the actual libstdc++ header contents.
- Provides very early detection of namespace pollution, missing declarations, or template-signature drift.

## Risks
- It does not inspect behavior, typedefs, or member functions beyond declaration compatibility.
- A class could be declared correctly here and still be broken semantically or operationally elsewhere.

## Test/Build Signals
- Contains `dg-do compile`, so only successful compilation is required.
- The absence of `main` is intentional: this file validates the header synopsis rather than runtime behavior.
