# Research: sources/libunwind/src/coredump/ucd_file_table.h

## Purpose
Declares the backing-file abstraction and table API used by the coredump subsystem.

## Important APIs/Data Structures
Defines `ucd_file_t` with `filename`, `fd`, `size`, and `image`; `ucd_file_table_t` with `uft_count`, `uft_size`, and `uft_files`; `ucd_file_index_t`; and the sentinel `ucd_file_no_index`. Declares the file and table lifecycle/lookup routines.

## Control Flow
No runtime logic lives here, but the API layout encodes a lazy-open/lazy-map ownership model where a table entry can exist before its file is opened or mapped.

## Dependencies
Depends on `libunwind_i.h`, `<stdint.h>`, and `<sys/types.h>`.

## Integration Points
Included by `_UCD_internal.h` and by the file-table implementation. It is the common contract for segment-to-file associations inside the coredump backend.

## Risks
The API exposes mutable structs directly, so callers can violate invariants if they bypass helper routines. The sentinel index convention also requires careful range checking everywhere it is consumed.

## Test/Build Signals
Compilation of both coredump parsing and file-table implementation verifies declaration consistency. Runtime tests should ensure out-of-range indices safely return `NULL`.
