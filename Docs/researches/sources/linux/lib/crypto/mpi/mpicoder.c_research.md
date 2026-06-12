# Research: sources/linux/lib/crypto/mpi/mpicoder.c

## Purpose
`mpicoder.c` converts MPIs to and from external big-endian byte and scatterlist formats.

## Important APIs/Data Structures
- `mpi_read_raw_data()` imports a raw positive big-endian byte stream.
- `mpi_read_from_buffer()` imports a two-byte bit-count-prefixed MPI.
- `mpi_read_buffer()` and `mpi_get_buffer()` export an MPI to big-endian bytes.
- `mpi_write_to_sgl()` exports into a scatterlist.
- `mpi_read_raw_from_sgl()` imports from a scatterlist.
- `MAX_EXTERN_MPI_BITS` caps external input at 16384 bits.

## Control Flow
Import paths strip leading zero bytes, compute bit and limb counts, allocate an MPI, then pack bytes into limbs from most-significant input toward least-significant limb order. Export paths compute output length, skip leading zero limbs/bytes when appropriate, endian-convert limbs, and copy into linear buffers or scatterlist mappings.

## Dependencies
- Includes bitops, byteorder, count-zero, scatterlist, string, export, and `mpi-internal.h`.
- Uses `sg_mapping_iter` with atomic scatterlist mapping flags.

## Integration Points
These exported APIs connect the MPI arithmetic layer to key parsing, signature encodings, and scatterlist-based crypto buffers.

## Risks
Scatterlist import/export must advance iterators and lengths exactly; malformed lengths return `-EINVAL` or `NULL`. Only 4-byte and 8-byte MPI limbs are supported by the export code.

## Test/Build Signals
Tests should cover leading zeros, zero-length values, maximum bit limit enforcement, short prefixed buffers, buffer overflow reporting, sign reporting, and scatterlists split at awkward byte boundaries.
