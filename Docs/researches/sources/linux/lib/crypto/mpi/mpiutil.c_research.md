# Research: sources/linux/lib/crypto/mpi/mpiutil.c

## Purpose
`mpiutil.c` provides allocation, resizing, assignment, copying, and freeing utilities for MPI objects and limb storage.

## Important APIs/Data Structures
- `mpi_alloc()` allocates an `MPI` object and optional limb array.
- `mpi_alloc_limb_space()` and `mpi_free_limb_space()` manage raw limb buffers.
- `mpi_assign_limb_space()` replaces an MPI's backing buffer.
- `mpi_resize()` grows an MPI limb array and zero-initializes new storage.
- `mpi_free()` releases an MPI, using sensitive free paths for limb data.
- `mpi_copy()` duplicates an MPI and clears immutable/constant flags.

## Control Flow
Allocation initializes all metadata fields. Resize is grow-only and copies existing allocated limbs into a new zeroed buffer. Free chooses the sensitive free path based on flags, warns on unexpected flag bits, and releases the object.

## Dependencies
- Includes `linux/export.h` and `mpi-internal.h`.
- Uses kernel allocation helpers such as `kmalloc_obj`, `kzalloc_objs`, `kfree_sensitive`, and `GFP_KERNEL`.

## Integration Points
All object-level MPI arithmetic depends on these functions for storage management and alias-safe temporary buffers.

## Risks
`mpi_assign_limb_space()` sets `alloced` to the result limb count, not necessarily the original allocation capacity. `mpi_copy()` is not exported in this file but is used internally by arithmetic code.

## Test/Build Signals
Build exports `mpi_alloc` and `mpi_free`. Tests should cover zero-limb allocation, resize preserving contents, sensitive freeing, copy metadata behavior, and allocation failure handling.
