# Research: sources/gcc/libgfortran/m4/product.m4

## Purpose
- Generates implementations of the `PRODUCT` intrinsic for supported element and result kinds.

## Important APIs/Data Structures
- Includes `ifunction.m4` and expands unmasked, masked, and scalar-mask reduction macros.
- Uses a scalar accumulator `result` initialized to one.
- Emits typed entry points only when both input and result kinds are available.

## Control Flow
- Unmasked sections multiply every source element into the accumulator.
- Masked sections skip unselected elements and preserve the multiplicative identity when no element is selected.
- Scalar-mask wrappers are provided through the generic template.

## Dependencies
- Depends on `iparm.m4`, `ifunction.m4`, and libgfortran descriptor/runtime helpers.
- Inherits rank-reduction and result-allocation behavior from the shared section template.

## Integration Points
- Generates `generated/product_*.c` implementations of the runtime intrinsic.
- Shares structure with `sum.m4`, changing only the identity and update operator.

## Risks
- Overflow behavior is entirely type-driven; the generator adds no protection or widening.
- Masked empty-section semantics rely on the identity value being correct for every emitted result type.

## Test/Build Signals
- Empty-section and masked-all-false cases are key because they validate identity handling.
- Build success depends on type guards and the shared generic reduction framework.
