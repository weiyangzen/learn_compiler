# Research: sources/linux/drivers/infiniband/core/packer.c

## Purpose

`packer.c` implements the generic InfiniBand record packing helpers used to translate between kernel C structures and management datagram byte layouts. It is driven by `struct ib_field` descriptor tables, so callers can describe bit offsets, word offsets, field sizes, and source structure offsets without writing custom marshalling code for each SA or MAD record.

## Important APIs/Data Structures

- `ib_pack()` exports structure-to-buffer packing for descriptor arrays.
- `ib_unpack()` exports buffer-to-structure unpacking for descriptor arrays.
- `struct ib_field` comes from `<rdma/ib_pack.h>` and supplies `offset_words`, `offset_bits`, `size_bits`, `struct_offset_bytes`, `struct_size_bytes`, and `field_name`.
- `value_read()` and `value_write()` are local helpers that load/store 1, 2, 4, or 8 byte scalar fields in big-endian protocol order.

## Control Flow

`ib_pack()` walks the descriptor table. Fields up to 32 bits are merged into a target `__be32` word with a computed mask and shift; fields from 33 to 64 bits are merged into a `__be64` region; wider byte-aligned fields are copied or zero-filled. Descriptors with `struct_size_bytes == 0` are treated as reserved fields and cause zero insertion.

`ib_unpack()` mirrors the same descriptor traversal, skipping reserved descriptors, extracting scalar values with mask/shift logic, and copying wider byte-aligned fields into the destination structure.

## Dependencies

- Linux endian helpers such as `be16_to_cpup()`, `cpu_to_be32()`, and `cpu_to_be64()`.
- `<linux/string.h>` for `memcpy()` and `memset()`.
- `<rdma/ib_pack.h>` for descriptor definitions and exported prototypes.
- Callers such as `sa_query.c` provide descriptor tables for path, multicast member, class port info, GUID info, and service records.

## Integration Points

The file is a low-level marshalling utility for RDMA management paths. SA query code calls it when building outgoing MAD payloads and decoding returned records. Because it is exported, other RDMA core or driver code can reuse descriptor-driven packing for protocol records that follow InfiniBand big-endian field layout.

## Risks

- Bit offsets and sizes are trusted from descriptor tables; incorrect descriptors silently produce protocol-incompatible MADs.
- The scalar mask expression for exactly 32-bit fields uses `1ull << size_bits`, which is valid for 32 but would be unsafe if the branch ever admitted 64-bit sizes.
- Wider fields only warn if not byte-aligned, then still copy by whole bytes, so a bad descriptor can lose bit precision.
- Pointer arithmetic on `void *` relies on GNU C behavior used by the kernel.

## Test/Build Signals

- Build coverage comes from successful compilation of exported `ib_pack` and `ib_unpack` users.
- Functional signals include SA path/service/multicast queries returning correctly decoded records.
- Negative signals include `pr_warn()` messages about unsupported field sizes or non-byte-aligned wide fields.
- Record-layout regressions are best caught by tests or traces that compare generated MAD payload bytes against IB/OPA specification layouts.
