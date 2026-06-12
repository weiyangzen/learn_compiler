# Research: sources/libunwind/include/libunwind-coredump.h

## Purpose
This header declares the helper API for unwinding from core files via `libunwind-coredump`. It provides lifecycle, thread-selection, backing-file management, and accessor callbacks that let the normal libunwind cursor machinery treat a core dump as a remote address space.

## Important APIs/Data Structures
- Opaque type: `struct UCD_info`.
- Lifecycle: `_UCD_create`, `_UCD_destroy`.
- Thread/process helpers: `_UCD_get_num_threads`, `_UCD_select_thread`, `_UCD_get_pid`, `_UCD_get_cursig`.
- Backing-file helpers: `_UCD_add_backing_file_at_segment`, `_UCD_add_backing_file_at_vaddr`.
- Accessor surface: `_UCD_find_proc_info`, `_UCD_put_unwind_info`, `_UCD_get_dyn_info_list_addr`, `_UCD_access_mem`, `_UCD_access_reg`, `_UCD_access_fpreg`, `_UCD_get_proc_name`, `_UCD_resume`, `_UCD_accessors`.

## Control Flow
- A caller creates a `UCD_info` from a core file, optionally selects a thread and adds backing files for missing mapped contents, then supplies `_UCD_accessors` to a libunwind address space.
- Normal unwinding subsequently flows through the callback set for memory/register/procedure queries.

## Dependencies
- Depends on the public `libunwind.h` API and on the optional coredump library being built by configure.

## Integration Points
- Installed only when `BUILD_COREDUMP` is enabled.
- Bridges offline core-file analysis into the same cursor/address-space model used by remote and local unwinding.

## Risks
- Correctness depends on accurate ELF/core parsing and backing-file mapping outside this header.
- The API exposes thread selection and memory overlays, so mismatches between the core image and backing files can yield misleading unwinds.

## Test/Build Signals
- Build signal is the presence of `libunwind-coredump` and this header in install artifacts.
- Runtime signal comes from coredump-oriented tests and successful backtraces over captured crash images.
