# Research: sources/linux/include/linux/mpi.h

## Purpose
`mpi.h` declares the kernel multi-precision integer abstraction used for large-number arithmetic in cryptographic code.

## Important APIs/Data Structures
It defines limb sizing macros, limb typedefs, `struct gcry_mpi`, `MPI`, `mpi_get_nlimbs()`, allocation/free/resize/copy routines, raw/scatterlist encoding and decoding, modular arithmetic, comparison, subtraction, bit operations, addition/subtraction modulo, multiplication, division remainder helpers, and inline `mpi_get_size()`.

## Control Flow
Callers allocate or decode an MPI, normalize or resize limb storage as needed, perform arithmetic or modular exponentiation, then encode the result back to buffers or scatterlists and free temporary MPIs.

## Dependencies
It depends on kernel integer types and scatterlist support. The implementation is split across MPI source files for utility, coder, modular, exponentiation, compare, add/subtract, multiply, divide, and bit operations.

## Integration Points
Used by asymmetric crypto and key handling paths that need bignum operations, such as public-key signature verification and modular exponentiation.

## Risks
Allocation size, sign handling, and normalization must be correct to avoid malformed crypto results. Sensitive values may require secure-memory semantics indicated by flags. Scatterlist length handling can truncate or overrun encoded integers.

## Test/Build Signals
Build signals include MPI library and crypto users. Runtime signals include public-key verification tests, modular exponentiation vectors, encoding/decoding round trips, and scatterlist I/O tests.
