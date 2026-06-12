# Research: sources/gcc/libvtv/testsuite/other-tests/field-test.cc

## Purpose
This testcase performs a vptr-swapping attack on objects stored inside a field-bearing aggregate. It checks that one swapped call is still accepted because the forged vptr remains in the valid set for the static type, while a second call through the opposite object should fail verification.

## Important APIs/Data Structures
- Important types are `base`, `derived`, `derived2`, and `my_struct`.
- Key helpers are `get_vtptr`, `set_vptr`, and `exchange_vtptr`.

## Control Flow
`main` allocates a `my_struct`, populates it with polymorphic objects, checks normal dispatch, swaps the vptrs of `bp` and `dp`, performs one call through `bp` that should still succeed with changed semantics, then calls through `dp` and expects not to continue past that point.

## Dependencies
It depends on `assert`, heap allocation, raw vptr manipulation, and compiler-generated VTV checks on the virtual `inc()` calls.

## Integration Points
This is one of the clearer demonstrations of the VTV threat model: membership in the static type's valid-vtable set is what is enforced, not full semantic equivalence of the swapped object.

## Risks
- The test is intentionally attack-oriented and uses undefined-behavior object manipulation by normal C++ standards.
- It prints raw pointers with `%x`, which is ABI-fragile but acceptable in the original debugging context.

## Test/Build Signals
The shell harness treats success as seeing the first attack pass and the second one fail verification.
