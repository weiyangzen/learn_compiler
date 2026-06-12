# Research: sources/gcc/libvtv/testsuite/other-tests/temp_deriv3.cc

## Purpose
This attack testcase is the pointer-introspection variant of `temp_deriv2.cc`. It exposes explicit `get_vtptr` and `set_vptr` helpers and prints raw vptr values before and after the swap, making it better for debugging than the earlier minimal variants.

## Important APIs/Data Structures
- Important helpers are `get_vtptr`, `set_vptr`, and `exchange_vtptr`.
- The polymorphic hierarchy matches the non-template attack case.

## Control Flow
`main` verifies normal dispatch, prints the original vptrs, swaps `bp` and `dp`, prints the forged vptrs, performs the first call that should still be accepted, and then makes the second call that should fail verification before the trailing diagnostics matter.

## Dependencies
It depends on `assert`, `printf`, raw vptr manipulation, and VTV-instrumented virtual calls.

## Integration Points
Compared with the other `temp_deriv*` files, this version is the clearest diagnostic artifact because it surfaces the actual pointer swap in the output.

## Risks
- The `%x` formatting for vptr values is not portable across pointer widths, but it reflects the historical debugging context of the test.

## Test/Build Signals
The shell harness again expects the run to reach the first-attack success message and then terminate on the second forged call.
