# Research: sources/linux/fs/xfs/scrub/xfblob.h

## Purpose
This header declares the xfile-backed blob storage interface for variable-length scrub and repair data, plus small helpers for storing and loading XFS names.

## Important APIs/data structures
`struct xfblob` contains the backing `xfile` and `last_offset` append cursor. `xfblob_cookie` is a `loff_t` offset into the xfile. Declared operations are `xfblob_create`, `xfblob_destroy`, `xfblob_load`, `xfblob_store`, `xfblob_free`, `xfblob_bytes`, and `xfblob_truncate`. Inline helpers `xfblob_storename` and `xfblob_loadname` bridge `struct xfs_name` to blob storage.

## Control flow
Callers create a blob store, append arbitrary byte sequences to receive cookies, retain cookies in their own records, and later load or free blobs by cookie. Name helpers store `xname->name` with `xname->len`; load fills the caller-provided name buffer and then sets `xname->len` to the requested size.

## Dependencies
The header depends on `struct xfile`, `loff_t`, `uint32_t`, and `struct xfs_name`. The implementation in `xfblob.c` provides validation and storage semantics.

## Integration points
This API complements `xfarray`: fixed-size array records can hold `xfblob_cookie` values for variable-length data. `trace.c` includes this header because tracepoints reference blob-related scrub structures elsewhere.

## Risks
`xfblob_loadname` trusts the caller-provided `size` as the resulting name length; callers must know the stored length and supply a buffer large enough. Cookies have no type distinction beyond `loff_t`, so mixing cookies between blob stores is a caller bug detected only opportunistically by the implementation.

## Test/build signals
Build users should include this header without needing implementation details. Runtime signals are correct name round-trips, `xfblob_loadname` length assignment, and error propagation from the underlying store/load/free calls.
