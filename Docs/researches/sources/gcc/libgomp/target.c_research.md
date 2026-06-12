# Research: sources/gcc/libgomp/target.c

## Purpose

`target.c` is libgomp's central OpenMP/OpenACC offloading runtime implementation. It discovers and initializes offload plugins, tracks registered device images, manages host-to-device mappings, launches target regions, supports target data/update/enter/exit flows, exposes OpenMP target allocation and copy APIs, handles reverse offload, and bridges newer interop and device-UID APIs. In effect, it is the coordination layer between compiler-emitted offload metadata, libgomp task/runtime state, and plugin-specific device operations.

## Important APIs And Data Structures

### Public/runtime entry points

- `GOMP_target` and `GOMP_target_ext` implement target region launch. The `_ext` form handles 16-bit map kinds, dependency/task integration, nowait behavior, and device-specific argument rewriting for teams/thread-limit values.
- `GOMP_target_data`, `GOMP_target_data_ext`, `GOMP_target_end_data`, `GOMP_target_update`, `GOMP_target_update_ext`, and `GOMP_target_enter_exit_data` implement OpenMP target data lifetime and explicit data motion directives.
- `GOMP_offload_register_ver` / `GOMP_offload_unregister_ver` register and unregister compiler-emitted offload images; legacy wrappers forward to the versioned forms.
- `omp_target_alloc`, `omp_target_free`, `omp_target_is_present`, `omp_target_memcpy`, plus related managed/page-locked helpers expose the OpenMP target memory APIs.
- `omp_get_uid_from_device`, `omp_get_device_from_uid`, `GOMP_interop`, and `omp_get_interop_*` implement newer OpenMP device identification and interop interfaces.
- `gomp_target_rev` is the reverse-offload entry invoked by device plugins when device code calls back into host OpenMP target handling.

### Core state

- `struct offload_image_descr` stores pending offload images by version, target type, host table, and target data pointer.
- Global arrays/counters `offload_images`, `num_offload_images`, `devices`, `num_devices`, and `num_devices_openmp` hold the discovered devices and all registered images.
- `omp_requires_mask` records process-wide OpenMP `requires` state and is validated across compilation units during image registration.
- `gomp_is_initialized` and `gomp_init_targets_once()` ensure plugin/bootstrap logic runs exactly once.
- `register_lock` serializes image registration/unregistration against device loading.

### Mapping structures

- The file uses the normal `splay_tree` host-to-device mapping plus a second `reverse_splay_tree` instantiation for reverse-offload function lookup.
- `struct target_mem_desc` is not defined here, but is the central allocation/mapping object threaded through almost every operation. This file populates its mapped-variable list, raw device allocation bounds, reference count, reverse-lookup storage, and linked-list nesting for target-data regions.
- `splay_tree_key` entries carry host range, device offset, refcount metadata, and auxiliary attachment information. Refcount handling is nuanced because structure-element maps may share effective refcount storage.
- `struct gomp_coalesce_buf` and `struct gomp_coalesce_chunk` implement small-copy coalescing for host-to-device transfers during map creation.

### Plugin/device abstraction

- `struct gomp_device_descr` is the plugin-facing device descriptor. This file relies on its capability bits and function pointers such as `init_device_func`, `load_image_func`, `alloc_func`, `host2dev_func`, `run_func`, `async_run_func`, `interop_func`, `page_locked_host_alloc_func`, and many others.
- `resolve_device()` is the main gatekeeper for converting user-visible device IDs into initialized device descriptors, while enforcing fallback/mandatory-offload semantics.

## Control Flow

### Initialization and plugin loading

`gomp_init_targets_once()` wraps `pthread_once` around `gomp_target_init()`. Under `PLUGIN_SUPPORT`, `gomp_target_init()` parses `OFFLOAD_PLUGINS`, loads each `libgomp-plugin-*` shared object, resolves required symbols with `dlopen`/`dlsym`, asks each plugin for device count and capabilities, expands one `gomp_device_descr` per target device, sorts OpenMP-capable devices before non-OpenMP devices, registers OpenACC-capable devices with `goacc_register`, finalizes `gomp_global_icv.default_device_var` if needed, stores `devices`/`num_devices*`, and registers `gomp_target_fini()` with `atexit()`. Without plugin support, initialization is a no-op and all target execution falls back to the host.

### Image registration and device image loading

Compiler-emitted constructors call `GOMP_offload_register_ver()`. That function validates libgomp version compatibility, extracts `omp requires` bits from the payload when present, rejects inconsistent `requires` usage across compilation units, then locks `register_lock` and loads the image onto every already-initialized device of the matching type via `gomp_load_image_to_device()`. It also appends the image descriptor to `offload_images` so future device initializations can replay it. `GOMP_offload_unregister_ver()` performs the inverse sequence, unloading from matching initialized devices and removing the descriptor from `offload_images`.

`gomp_load_image_to_device()` is the bridge from compiler metadata to runtime mappings. It decodes the host function/variable tables, calls the plugin's `load_image_func()` to receive target addresses, verifies entry counts and variable sizes, builds an immortal `target_mem_desc`, inserts function and variable mappings into `devicep->mem_map`, optionally builds reverse-offload function mappings in `mem_map_rev`, and copies a per-device `gomp_offload_icvs` structure to the target if the plugin exposes an ICV slot. `gomp_unload_image_from_device()` removes those mappings and frees the reverse-lookup allocation when unloading.

### Device resolution and lifecycle

Most public APIs start by calling `resolve_device()`. It forces initialization, remaps special device IDs such as `GOMP_DEVICE_ICV` or `GOMP_DEVICE_DEFAULT_OMP_61` to the current ICV default device, treats host/fallback IDs as `NULL`, and enforces `OMP_TARGET_OFFLOAD=MANDATORY` fatal paths when required. For a concrete hardware device, it locks the device descriptor, lazily initializes it with `gomp_init_device()` if still uninitialized, rejects finalized devices, and returns the descriptor. `gomp_init_device()` calls the plugin's `init_device_func()`, loads all previously registered images of matching type, initializes OpenACC async queues, and marks the device initialized. `gomp_fini_device()` and `gomp_unload_device()` perform the inverse operations during shutdown.

### Mapping and unmapping variables

`gomp_map_vars_internal()` is the core mapper for both target execution and target-data-style directives. It optionally expands iterator maps, allocates a `target_mem_desc`, scans the map list once to classify each entry, identify already-present mappings in the splay tree, compute aggregate device allocation size/alignment, track missing mappings, and build coalescing chunks for small synchronous host-to-device copies. It then allocates device memory if needed and scans again to create new map entries, copy data, handle firstprivate storage, attach/use-device-pointer semantics, structure/array-section handling, present/if-present rules, pointer-set remapping, and reference-count updates. Existing mappings are handled through `gomp_map_vars_existing()`, while explicit refcount helpers `gomp_increment_refcount()` and `gomp_decrement_refcount()` enforce OpenMP's "adjust at most once per construct" behavior through an optional hash set of seen refcount cells.

`gomp_unmap_vars_internal()` performs structured unmapping, including optional copy-back, refcount decrement, detach handling, and deferred removals from the mapping tree. `gomp_unmap_vars()` is the synchronous wrapper; asynchronous OpenACC-style unmapping uses a different wrapper with async queue propagation. For `target enter/exit data`, `GOMP_target_enter_exit_data()` may split the mapping list into smaller `gomp_map_vars()` calls so entries can be independently released later, while `gomp_exit_data()` specifically handles detach/from/delete/release kinds and batches splay-tree removals after copy-back.

### Executing target regions

`GOMP_target()` is the older synchronous entry. It resolves the device, rejects unsupported/shared-memory devices for this ABI, looks up the target function address with `gomp_get_target_fn_addr()`, and falls back to host execution if the device cannot run the region. Otherwise it creates a refcount-tracking hash table, maps variables with `gomp_map_vars()`, invokes `devicep->run_func()` with the device entry point and mapped argument block, then unmaps with copy-back.

`GOMP_target_ext()` adds most of the modern runtime behavior. It parses the `args` vector to discover existing `num_teams` and `thread_limit` values, rewrites them using per-device offload ICVs when needed, masks unsupported flags such as `nowait` when the plugin lacks async execution, creates explicit target tasks when `nowait` plus dependencies/tasks permit it, eagerly copies `firstprivate` data to host scratch storage before dependency waits when necessary, falls back to host execution if the device/function is unsuitable, skips mapping entirely for shared-memory devices, otherwise maps with `gomp_map_vars()`, runs the plugin kernel, unmaps, and finally copies back the per-device ICV block via `gomp_copy_back_icvs()`.

`gomp_target_task_fn()` is the asynchronous worker path used by target tasks. Depending on task type, it either launches a target region asynchronously, performs a target update, or processes enter/exit-data mappings.

### Reverse offload

`gomp_target_rev()` handles device-initiated reverse offload. It uses `mem_map_rev` to translate a device function pointer back to the host function, copies mapping arrays back from device memory when necessary, reconstructs host-visible firstprivate data, resolves each device address either from just-copied mapping metadata or via a slow full reverse search over `mem_map`, and eventually invokes the recovered host function with rebuilt host argument pointers. The code explicitly only supports 64-bit hosts and assumes reverse offload is rare enough that slow reverse tree scans are acceptable.

### Memory and utility APIs

The file also implements `omp_target_alloc/free`, managed allocation wrappers, page-locked host allocation discovery through a single selected plugin, pointer-presence queries, and target memcpy helpers that route copies between host and device using the appropriate plugin operation based on source/destination device classes.

### Interop and device UID APIs

`GOMP_interop()` and `gomp_interop_internal()` implement OpenMP interop `init/use/destroy` sequencing, optionally via a task when `nowait` is requested and stream-backed interop objects are involved. The getter family `omp_get_interop_int/ptr/str/name/type_desc/rc_desc` delegates property access to plugin callbacks after device resolution and range checking. Separately, `omp_get_uid_from_device()` and `omp_get_device_from_uid()` expose stable string identifiers, lazily asking the plugin for a UID or synthesizing `OMP_DEV_<n>` when the plugin does not provide one.

## Dependencies

### Internal headers and runtime services

- `libgomp.h`, `oacc-plugin.h`, `oacc-int.h`, and `gomp-constants.h` provide the runtime types, map-kind constants, plugin ABI, task/team support, and OpenACC queue APIs this file orchestrates.
- `splay-tree.h` is instantiated twice: once for normal host-to-device mappings and once for reverse-offload device-to-host function lookup.
- `hashtab.h` is used to deduplicate refcount updates within a single mapping/unmapping construct.
- Many helper functions are external to this file, including `gomp_malloc`, `gomp_fatal`, `gomp_error`, `gomp_thread`, `gomp_icv`, `gomp_create_target_task`, `gomp_task_maybe_wait_for_dependencies`, `goacc_init_asyncqueues`, `goacc_fini_asyncqueues`, and `goacc_register`.

### System/runtime libraries

- `pthread_once` and libgomp mutex helpers enforce one-time initialization and serialized device/map manipulation.
- `dlopen`, `dlsym`, and `dlclose` are required when plugin support is enabled.
- Standard C library facilities are used heavily for allocation, string formatting, assertions, error handling, and memcpy.

## Integration Points

- Compiler-generated offload tables and constructors/destructors integrate through `GOMP_offload_register*_ver` and `GOMP_offload_unregister*_ver`.
- Device plugins integrate through the `GOMP_OFFLOAD_*` symbol set loaded in `gomp_load_plugin_for_device()`. The file assumes specific required/optional callbacks based on reported capability bits.
- OpenMP front-end lowering integrates through `GOMP_target*`, `GOMP_target_data*`, `GOMP_target_update*`, `GOMP_target_enter_exit_data`, `GOMP_teams*`, target memory APIs, and interop APIs.
- OpenACC runtime support is partially integrated here via async copy helpers, queue lifecycle setup/teardown, and plugin registration.
- Process-global OpenMP ICV configuration feeds into offload-image ICV copies and per-device teams/thread-limit rewriting.

## Risks

- The mapping logic is highly stateful and complex. `gomp_map_vars_internal()` mixes map-kind decoding, allocation sizing, copy scheduling, pointer-attach semantics, structure-element refcount coupling, iterator expansion, and coalescing. This is a high-regression surface for any change to OpenMP map semantics.
- Correctness depends on plugin ABI discipline. Mismatched image entry counts, bad size reporting, missing required callbacks, or inconsistent capability flags often terminate via `gomp_fatal`.
- Device locking must stay balanced across many fatal and fallback paths. Several helpers explicitly unlock before calling `gomp_fatal`, which suggests lock-leak risk if future edits miss that pattern.
- Reverse offload support is intentionally slow and constrained. It scans the full mapping tree for reverse lookups, assumes 64-bit hosts, and documents that broader device-affecting constructs are unsupported in the reverse-offload context.
- Shared-memory devices are treated as a special class across many APIs. Any capability mismatch between plugin behavior and libgomp assumptions could silently route execution through the wrong mapping path or host fallback.
- `omp_requires_mask` is global and process-wide. Mixed compilation-unit behavior is intentionally fatal, so build-system or LTO interactions can surface as runtime incompatibilities rather than compile-time errors.
- Page-locked host memory assumes at most one plugin family provides that service for the process lifetime; multiple candidates are treated as fatal ambiguity.

## Test/Build Signals

- The file is compiled in two materially different modes: with and without `PLUGIN_SUPPORT`. The non-plugin build turns target initialization into a stub and implicitly exercises host fallback behavior only.
- Additional conditional compilation around `HAVE_SYNC_BUILTINS`, `HAVE_INTTYPES_H`, and OpenACC/plugin optional callbacks indicates multiple portability configurations that should be tested separately.
- Numerous `assert()` calls encode internal invariants around reverse maps, attachment handling, and coalescing behavior; debug builds are likely to catch integration problems that release builds would convert into harder-to-diagnose misbehavior.
- Frequent `gomp_fatal()` checks act as strong runtime validation signals for plugin conformance, mapping consistency, `requires` consistency, device state transitions, and unsupported offload scenarios.
- The presence of both synchronous and asynchronous paths (`run_func` vs `async_run_func`, sync vs async copies, target tasks, interop-nowait tasking) suggests meaningful coverage requires task/dependency, OpenMP target, OpenACC async, and plugin lifecycle tests rather than just simple target launch smoke tests.
