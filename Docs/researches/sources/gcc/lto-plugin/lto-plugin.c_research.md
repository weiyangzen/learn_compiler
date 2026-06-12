# Research: sources/gcc/lto-plugin/lto-plugin.c

**Purpose**

- Implements GCC's linker plugin entrypoint for LTO-capable linkers such as GNU ld, gold, and mold.
- Claims LTO object files, exports symbol information to the linker, writes a resolution file, and invokes `lto-wrapper` to produce final objects.

**Important APIs/data structures**

- Public plugin API entrypoint: `onload(struct ld_plugin_tv *tv)`.
- Linker callback hooks: `claim_file_handler_v2`, `all_symbols_read_handler`, `cleanup_handler`.
- Core state structures: `plugin_symtab`, `plugin_objfile`, `plugin_file_info`, `plugin_offload_file`, and `sym_aux`.
- External libraries/APIs: linker `plugin-api.h`, `simple-object.h`, libiberty allocation/string/process helpers, `hashtab.h`, pthread mutexes when enabled.

**Control flow**

- `onload` walks the transfer vector, captures linker-provided callbacks, parses `-plugin-opt` options, negotiates API version, and registers claim/cleanup/all-symbols-read hooks.
- `claim_file_handler_v2` opens candidate objects with `simple_object_start_read`, scans `.gnu.lto_.symtab` and optional `.gnu.lto_.ext_symtab`, detects offload metadata, and calls `add_symbols` or `add_symbols_v2`.
- Duplicate linker-visible symbols are collapsed via `resolve_conflicts`, with deferred private resolution kept in a secondary conflict table.
- `all_symbols_read_handler` fetches final linker resolutions, writes the resolution file, derives `-flinker-output=` mode, emits offload object lists if needed, and launches `lto-wrapper`.
- `exec_lto_wrapper` serializes arguments into an `@file`, spawns the wrapper via `pex_*`, reads output object paths, and re-injects them into the linker.
- `cleanup_handler` removes temporary files unless `-save-temps`, `-debug`, or incremental-LTO cache rules require retention.

**Dependencies**

- Requires `config.h` feature macros from `configure.ac`.
- Depends on linker plugin hooks such as `register_claim_file`, `add_symbols`, `get_symbols`, `add_input_file`, and optionally API v1 negotiation.
- Reads GCC-produced LTO sections and relies on `lto_resolution_str`/LTO metadata definitions from GCC headers.

**Integration points**

- Sits between the linker and GCC's LTO backend: linker callbacks enter here; `lto-wrapper` is the outbound execution path.
- Uses `COLLECT_GCC_OPTIONS` to respect driver-level flags like `-fno-use-linker-plugin`, `-save-temps`, and `-flto-incremental=`.
- Emits temporary files consumed by later GCC stages: the resolution file, wrapper args file, and optional offload object list.

**Risks**

- Section parsing is low-level and trusts binary layout details; malformed or truncated objects can trip fatal paths.
- Conflict-resolution logic is subtle and can mis-handle duplicate-symbol edge cases if linker semantics change.
- Temporary-file lifecycle is complex, especially with incremental LTO and offload ordering constraints.
- Behavior varies by linker API generation and host threading support, so portability bugs can hide behind configuration branches.

**Test/build signals**

- Build success requires matching plugin API headers, libiberty, simple-object support, and configured feature macros.
- Runtime signals include successful `claim_file` registration, creation of a valid resolution file, and nonzero wrapper output objects.
- Failures usually appear as linker plugin diagnostics, `lto-wrapper failed`, corrupt-object fatal messages, or missing callback registrations.
