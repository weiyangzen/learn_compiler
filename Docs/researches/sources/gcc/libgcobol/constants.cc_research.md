# Research: sources/gcc/libgcobol/constants.cc

## Purpose
`constants.cc` materializes the runtime’s built-in COBOL constants and global register-like fields as `cblc_field_t` objects with backing storage. It gives generated programs stable global symbols for literals such as `SPACE`, `LOW_VALUES`, `_FILE_STATUS`, device names, and the composite `DEBUG-ITEM` layout.

## Important APIs/data structures
- `int __gg__globals_are_initialized` is a one-time runtime initialization guard used when the first `PROGRAM-ID` executes.
- `INTEGER_CONSTANT1` and `INTEGER_CONSTANT2` macros generate mangled one- and two-character numeric constant fields.
- `cblc_field_t` from `gcobolio.h` is the core data structure. Every constant here populates its fields directly: `data`, `capacity`, `attr`, `type`, `encoding`, `parent`, and record-layout metadata.
- Exported globals include:
  - `__ggsr__space`, `__ggsr__spaces`, `__ggsr__low_values`, `__ggsr__zeros`, `__ggsr__high_values`, `__ggsr__quotes`, `__ggsr__nulls`
  - `__ggsr___file_status`, `__ggsr__upsi_0`, `_dev_*` filename literals
  - `__ggsr__argi`
  - `__ggsr__debug_item` plus child fields such as `DEBUG-LINE`, `DEBUG-NAME`, `DEBUG-SUB-*`, and `DEBUG-CONTENTS`

## Control flow
- There is no operational control flow in the usual sense; the file is almost entirely static initialization.
- Initialization proceeds in declaration order:
  - backing byte arrays are declared,
  - `cblc_field_t` descriptors are bound to those arrays,
  - grouped fields such as `DEBUG-ITEM` establish parent/offset relationships into shared storage.
- The resulting objects become ready as soon as the runtime library is loaded.

## Dependencies
- Includes `ec.h`, `io.h`, `common-defs.h`, and `gcobolio.h` for enum values, field types, attribute flags, and ABI-compatible struct definitions.
- Uses `cbl_encoding_t` values from `encodings.h` indirectly through `gcobolio.h`; nearly all built-ins default to `iconv_CP1252_e`.
- Relies on the exact `cblc_field_t` layout matching code-generator-side structures.

## Integration points
- Generated COBOL code can reference these globals by their mangled symbol names instead of constructing equivalent literals at runtime.
- `_FILE_STATUS` and `DEBUG-ITEM` tie directly into runtime I/O status propagation and debugging/introspection features.
- Device literals such as `/dev/stdin` and `/dev/null` are reusable inputs for file open/remove logic in `gfileio.cc`.
- The shared field ABI means compiler-emitted metadata, runtime code, and debugger support all depend on these objects matching expected layouts.

## Risks
- The file is ABI-sensitive: any drift in `cblc_field_t` layout, attribute bits, or type enums breaks generated code immediately.
- `INTEGER_CONSTANT2` appears to be fragile maintenance territory: in the current text it uses `.allocate` instead of `.allocated` and omits commas near `encoding/alphabet`, which suggests the macro may be dormant or under-tested.
- Most constants hard-code `iconv_CP1252_e`, which is simple but may be surprising if runtime-wide encoding defaults evolve.
- `DEBUG-ITEM` is manually laid out by byte offsets; changes to the COBOL debug schema require synchronized updates across all child descriptors.

## Test/build signals
- Build signal: successful compilation proves the designated initializers and field/type enums are still compatible with the active headers.
- Runtime signal: generated code can resolve symbols like `__ggsr__space` and write/read `_FILE_STATUS` correctly.
- Debug signal: `DEBUG-ITEM` subfields should expose consistent offsets and capacities to debugger or runtime tracing paths.
- Weak signal: because most content is static data, coverage depends on downstream code paths that reference these globals rather than on direct unit tests in this file.
