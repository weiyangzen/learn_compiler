# Research: sources/linux/scripts/dtc/libfdt/libfdt.h

## Purpose
`libfdt.h` is the public C API for manipulating flattened device tree blobs. It declares error codes, constants, traversal helpers, header accessors, read-only queries, sequential-write construction, read-write mutation, overlay application, and typed convenience wrappers.

## Important APIs/Data Structures
- Error namespace: `FDT_ERR_*`, `FDT_ERR_MAX`, and `FDT_MAX_PHANDLE`.
- Low-level APIs: `fdt_offset_ptr()`, `fdt_next_tag()`, endian-safe `fdtXX_ld()`/`fdtXX_st()`.
- Traversal/read APIs: `fdt_next_node()`, subnode iteration macro, path/name/property/phandle/string-list/compatible helpers.
- Construction APIs: `fdt_create*()`, `fdt_add_reservemap_entry()`, `fdt_begin_node()`, `fdt_property*()`, `fdt_finish()`.
- Mutation APIs: `fdt_open_into()`, `fdt_pack()`, `fdt_setprop*()`, `fdt_appendprop*()`, `fdt_add_subnode*()`, `fdt_delprop()`, `fdt_del_node()`.
- Overlay/debug APIs: `fdt_overlay_apply()`, `fdt_overlay_target_offset()`, `fdt_strerror()`.

## Control Flow
The header itself has no runtime control flow beyond inline wrappers and macros. It defines the expected lifecycle: validate or open a blob, traverse/query it, optionally normalize it with `fdt_open_into()` before mutation, construct new blobs through the sequential-write state machine, and apply overlays through the overlay API. Many wrappers convert native integers or strings into the byte representation expected by lower-level functions.

## Dependencies
- Includes `libfdt_env.h` for fixed-width types, byte-order helpers, and libc declarations.
- Includes `fdt.h` for binary layout structs and tag constants.
- Uses `extern "C"` guards for C++ consumers and `SWIG` guards around APIs unsuitable for bindings.

## Integration Points
- This is the header external tools, bootloaders, kernels, and dtc utilities include to call libfdt.
- Its declarations correspond to implementations in `fdt.c`, `fdt_ro.c`, `fdt_rw.c`, `fdt_sw.c`, `fdt_wip.c`, `fdt_addresses.c`, `fdt_overlay.c`, `fdt_empty_tree.c`, and `fdt_strerror.c`.
- Header accessor macros directly interpret `struct fdt_header` fields in a caller-provided buffer.

## Risks
- The API convention mixes non-negative offsets/lengths with negative errors; callers must not treat every positive return as failure.
- Mutating APIs can invalidate cached offsets, a point documented repeatedly in the header comments.
- Inline helpers are part of source-level API compatibility; changing signatures or semantics affects many external projects.
- Public error numbers and format constants must remain stable.

## Test/Build Signals
- Build signal: C and C++ users can include the header and link against libfdt implementations.
- API signal: public prototypes match implementation signatures and typed inline helpers compile without warnings.
- Compatibility signal: existing external libfdt callers continue to build when using traversal, construction, mutation, and overlay APIs.
