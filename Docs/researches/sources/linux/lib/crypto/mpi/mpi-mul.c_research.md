# Research: sources/linux/lib/crypto/mpi/mpi-mul.c

## Purpose
`mpi-mul.c` implements signed MPI multiplication and modular multiplication.

## Important APIs/Data Structures
- `mpi_mul(w, u, v)` multiplies two MPIs and writes the signed product.
- `mpi_mulm(w, u, v, m)` multiplies and reduces modulo `m`.
- Uses `mpihelp_mul()` for limb multiplication.
- Uses temporary limb buffers when the destination aliases an input.

## Control Flow
The larger operand is selected as `u` to satisfy helper preconditions. The destination is resized or replaced with temporary limb space if resizing would clobber aliased inputs. Empty multiplicands produce zero; otherwise `mpihelp_mul()` writes the product and reports the high carry limb used to trim the result size.

## Dependencies
- Includes `linux/export.h` and `mpi-internal.h`.
- Depends on `mpiutil.c` allocation helpers and `mpih-mul.c` limb multiplication.

## Integration Points
`mpi_powm()` uses lower-level multiplication helpers directly, while exported callers can use `mpi_mul()` and `mpi_mulm()` for object-level arithmetic.

## Risks
Aliasing behavior is subtle because `w->d` can equal `u->d` or `v->d`. Product sign is assigned as XOR of operand signs even when the product becomes zero.

## Test/Build Signals
Build exports `mpi_mul` and `mpi_mulm`. Tests should cover zero operands, self multiplication, destination aliasing, carry/no-carry high limbs, negative signs, and modular product reduction.
