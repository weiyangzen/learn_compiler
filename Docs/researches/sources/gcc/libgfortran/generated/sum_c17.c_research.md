# Research: sources/gcc/libgfortran/generated/sum_c17.c

## Purpose
Implements the `SUM` intrinsic specialization for `GFC_COMPLEX_17`, including masked and unmasked variants. It reduces a complex(kind=17) array over one dimension and returns a result array with one fewer dimension.

## Important APIs/data structures
Exports `sum_c17`, `msum_c17`, and `ssum_c17`, using `gfc_array_c17` descriptors plus `gfc_array_l1` and `GFC_LOGICAL_4` for masks. The implementation relies on descriptor rank/extent/stride helpers, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFOR_POINTER_TO_L1`, `bounds_ifunction_return`, `bounds_equal_extents`, `xmallocarray`, and `runtime_error`.

## Control flow
The plain path validates the reduction dimension, computes result extents with one dimension removed, allocates or verifies the return descriptor, and accumulates along the reduced axis. The array-mask path either delegates to the plain path for a null mask or performs masked accumulation after validating mask kind and shape; the scalar-mask path delegates when the mask is true and otherwise fills the result with zeros.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_COMPLEX_17` is available, again through a duplicated compile-guard condition. This makes both build availability and test reachability relatively target-specific.

## Integration points
This file is a precision-specific member of libgfortran’s generated `SUM` reduction family. It is used by lowered Fortran reductions on complex(kind=17) arrays with optional mask arguments.

## Risks
Because the element kind is unusual, target coverage may be limited. The array-mask path is the highest-risk logic due to mask representation conversion, byte-stride traversal, and the need to keep source, mask, and destination counters in sync.

## Test/build signals
The structure matches the standard generated reduction template used by libgfortran. There are no file-local tests, so expected evidence comes from guarded builds and regression suites that exercise complex(kind=17) `SUM` with plain and masked forms.
