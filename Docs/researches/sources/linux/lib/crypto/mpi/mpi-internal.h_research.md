# Research: sources/linux/lib/crypto/mpi/mpi-internal.h

## Purpose
`mpi-internal.h` defines the internal MPI limb API, shared macros, helper prototypes, and type glue used by the MPI implementation files.

## Important APIs/Data Structures
- `mpi_ptr_t` is a pointer to MPI limbs; `mpi_size_t` is a signed limb count.
- `RESIZE_IF_NEEDED()`, `MPN_COPY()`, `MPN_COPY_DECR()`, `MPN_ZERO()`, and `MPN_NORMALIZE()` are common storage macros.
- `struct karatsuba_ctx` stores recursive multiplication scratch buffers.
- Declares `mpihelp_*` arithmetic, comparison, multiplication, division, and shift helpers.
- Defines `W_TYPE_SIZE`, `UWtype`, `UHWtype`, and GCC mode typedefs for `longlong.h`.

## Control Flow
This header has no runtime top-level flow. It centralizes inline resizing, normalization, and division-by-preinverse macros used by the C files.

## Dependencies
- Includes Linux module, kernel, slab, string, MPI, and errno headers.
- Includes `mpi-inline.h` for GCC builds after type setup.

## Integration Points
Every MPI source file in this work item includes this header. It is the bridge between public `linux/mpi.h` types and private limb algorithms.

## Risks
Macros evaluate pointer arguments directly and assume valid sizes. `assert()` logs but does not stop execution. Changing `KARATSUBA_THRESHOLD` affects recursion depth, memory use, and performance.

## Test/Build Signals
The whole MPI subtree is the build signal for this header. Tests should exercise resize paths, normalization, Karatsuba multiplication thresholds, and division preinverse code paths on both 32-bit and 64-bit limbs.
