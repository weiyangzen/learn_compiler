# Research: sources/gcc/libgcobol/gfileio.h

## Purpose
`gfileio.h` is the public-facing declaration layer for the default `libgcobol` file-I/O backend. It defines the supplemental data structures used by indexed and relative file handling and declares the exported C entry points that generated code calls.

## Important APIs/data structures
- `struct file_hole_t` records a deleted/available region with `location` and `size`.
- `struct file_index_t` wraps an in-memory multimap from encoded key bytes to record positions plus iterators used for current traversal state.
- `class supplemental_t` aggregates backend-only runtime state:
  - `holes` for free-space tracking
  - `indexes` for indexed-file key lookup
  - `uniques` for uniqueness metadata per key
- Exported C API:
  - `__gg__handle_error`
  - `__gg__file_open`
  - `__gg__file_reopen`
  - `__gg__file_close`
  - `__gg__file_read`
  - `__gg__file_write`

## Control flow
- The header itself does not implement behavior, but it defines the control boundary:
  - callers create or receive `cblc_file_t` objects from the runtime ABI,
  - `gfileio.cc` attaches a `supplemental_t` instance when needed,
  - exported entry points transition the file state through open/read/write/close operations.
- `file_index_t` iterators imply indexed-file reads and `START` operations maintain cursor-like state across calls.

## Dependencies
- Requires `std::multimap` and `std::vector`.
- Depends on `cblc_file_t` and `cblc_field_t` from `gcobolio.h`, even though this header relies on them being available before inclusion.
- The actual implementations live in `gfileio.cc`.

## Integration points
- `gcobolio.h` forward-declares `supplemental_t`; this header provides the concrete definition used only by the file-I/O backend.
- `gfileio.cc` uses `supplemental_t` to store transient structures that do not belong in the ABI-stable `cblc_file_t` layout.
- Generated COBOL code and runtime wrappers link against the declared `__gg__file_*` symbols.

## Risks
- The header exposes `supplemental_t` internals tightly coupled to the current in-memory indexed-file implementation; swapping implementations may require API churn.
- It assumes inclusion order or prior declarations for `cblc_file_t` and `cblc_field_t`, which makes it less self-contained than a fully standalone public header.
- Iterator members in `file_index_t` are sensitive to container mutation rules; incorrect updates in the implementation can invalidate traversal state.

## Test/build signals
- Build signal: translation units including this header must also see the runtime field/file definitions and STL types needed for these declarations.
- Runtime signal: indexed-file operations should populate `supplemental_t::indexes` and traverse them without iterator misuse.
- Integration signal: the exported `__gg__file_*` symbols must match implementation signatures exactly for generated programs to link.
