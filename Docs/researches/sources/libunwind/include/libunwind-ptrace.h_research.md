# Research: sources/libunwind/include/libunwind-ptrace.h

## Purpose
This header declares the helper API for ptrace-based remote unwinding through `libunwind-ptrace`. It wraps a traced process in the accessor callbacks libunwind expects for a remote address space.

## Important APIs/Data Structures
- Lifecycle helpers: `_UPT_create`, `_UPT_destroy`.
- Accessor callback set: `_UPT_find_proc_info`, `_UPT_put_unwind_info`, `_UPT_get_dyn_info_list_addr`, `_UPT_access_mem`, `_UPT_access_reg`, `_UPT_access_fpreg`, `_UPT_get_proc_name`, `_UPT_resume`.
- Shared accessor table: `_UPT_accessors`.

## Control Flow
- A caller creates a ptrace-backed context object, attaches `_UPT_accessors` to an unwind address space, and then standard libunwind cursor operations route all remote memory/register queries through this callback surface.
- Cleanup runs through `_UPT_destroy`.

## Dependencies
- Depends on public `libunwind.h`, `sys/types.h`, and the optional ptrace library build.

## Integration Points
- Installed only when `BUILD_PTRACE` is enabled.
- Parallel in shape to `libunwind-coredump.h`, but live-process oriented rather than offline-core oriented.

## Risks
- ptrace semantics vary across OSes and privilege contexts, so behavior outside Linux-like environments is fragile.
- The header notes this is not really part of the stable public libunwind API, which implies looser compatibility guarantees.

## Test/Build Signals
- Build signal is generation of the ptrace helper library and installation of this header.
- Runtime signal comes from remote-unwind/ptrace tests and successful frame traversal against live traced processes.
