# Research: sources/gcc/libgfortran/io/unix.h

## Purpose
`unix.h` defines the abstract stream interface used by libgfortran’s I/O runtime. It is the contract between higher-level statement/unit logic and the concrete backends implemented in `unix.c`.

## Important APIs/data structures
- `struct stream_vtable` defines the backend operations:
  - `read`, `write`, `seek`, `tell`, `size`, `trunc`, `flush`, `close`, `markeor`.
- `struct stream` contains only a `vptr`, making the interface effectively object-oriented in C.
- Inline dispatch helpers wrap the vtable:
  - `sread`, `swrite`, `sseek`, `stell`, `ssize`, `struncate`, `sflush`, `sclose`, `smarkeor`.
- Public factory/query APIs declared here:
  - stream creation: `open_external`, `open_internal`, `open_internal4`
  - internal-memory helpers: `mem_alloc_w`, `mem_alloc_r`, `mem_alloc_w4`, `mem_alloc_r4`
  - stdio stream accessors: `input_stream`, `output_stream`, `error_stream`
  - file identity and registry helpers: `compare_files`, `compare_file_filename`, `find_file`, `close_share`
  - filesystem inquiry helpers: `file_exists`, `file_size`, `inquire_sequential`, `inquire_direct`, `inquire_formatted`, `inquire_unformatted`, `inquire_read`, `inquire_write`, `inquire_readwrite`
  - terminal/preconnected helpers: `flush_if_preconnected`, `stream_isatty`, `stream_ttyname`
- `TTY_NAME_MAX` fallback logic standardizes buffer sizing for tty-name queries.

## Control flow
- This header does not implement runtime control flow, but it shapes it in two ways:
  - Higher-level code calls only the inline `s*` helpers and remains backend-agnostic.
  - Concrete backends in `unix.c` must populate a `stream_vtable` matching this contract, so every read/write/seek/flush path eventually routes through these function pointers.
- `smarkeor` is noteworthy because it exposes an explicit end-of-record hook in the stream contract; higher layers use it after record transitions even though some backends implement it as a no-op.

## Dependencies
- Includes `io.h` for `gfc_offset`, `gfc_unit`, `st_parameter_open`, `unit_flags`, `gfc_char4_t`, and `GFC_IO_INT`.
- The declarations here are implemented primarily in `unix.c`, while consumers include `transfer.c`, `unit.c`, and other I/O-layer sources.

## Integration points
- `transfer.c` depends on the inline wrappers for all stream movement and flushing. Record management in that file is intentionally written against this abstraction instead of raw file descriptors.
- `unit.c` uses the declared constructors for preconnected units and internal files.
- Any alternate platform backend would need to preserve this exact ABI and semantic contract, which makes the header the effective seam for replacing `unix.c`.

## Risks
- The interface is intentionally minimal, so semantic expectations are carried mostly by convention and comments in `unix.c`. Changing a function pointer signature or the meaning of operations like `markeor` or `trunc` would ripple through the entire I/O runtime.
- The inline wrappers do not validate `s` or `vptr`, so callers assume fully initialized stream objects; partial construction bugs become hard crashes.
- `compare_files` is declared here but not defined in these listed sources, so users of the header rely on additional translation units beyond the local subset.

## Test/build signals
- Because the interface is header-only at the call site, ABI drift between this header and `unix.c` implementations would be caught only at compile/link time or by runtime crashes, not by type-erased indirection.
- Tests that mix external files, internal files, and preconnected streams are good signals that all vtable implementations satisfy the same contract.
- Platform coverage for `TTY_NAME_MAX` and tty-name helpers matters because this header provides the fallback compile-time constants used by callers.
