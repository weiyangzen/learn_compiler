# Research: sources/linux/tools/perf/util/debuginfo.c

## Purpose
`debuginfo.c` opens DWARF debug information for binaries and distro debuginfo files using elfutils DWFL. It resolves alternate debuginfo paths, captures build IDs, computes module text offsets, and optionally fetches source files through debuginfod.

## Important APIs/Data Structures
- `debuginfo__new()` tries distro-specific debuginfo locations and then the given binary under symfs.
- `debuginfo__delete()` releases DWFL state.
- `debuginfo__get_text_offset()` locates the relocated `.text` section offset for kernel modules.
- `get_source_from_debuginfod()` is available when debuginfod support is compiled in.
- `offline_callbacks` configures DWFL for offline ELF/debuginfo lookup using build IDs.

## Control Flow
`debuginfo__new()` creates a temporary DSO for the path, reads and attaches a build ID when available, then iterates known distro debuginfo binary types. For each candidate path, `__debuginfo__new()` allocates `struct debuginfo` and calls `debuginfo__init_offline_dwarf()`, which opens the ELF, starts DWFL reporting, reports the offline module, obtains DWARF and bias, records the build ID pointer, and ends reporting.

If no separate debuginfo file opens, the code joins the path with symfs and tries the original binary. Text offset lookup asks DWFL for relocation sections and returns the `.text` section address, optionally adjusted by file offset.

## Dependencies
- Requires libdw/DWFL and ELF/GELF types through `debuginfo.h`/`dwarf-aux.h`.
- Uses perf DSO, build-id, symbol symfs, and debug logging helpers.
- Optional `elfutils/debuginfod.h` support for source lookup.

## Integration Points
- Used by perf probe and source/srcline paths that need DWARF access.
- DSO binary type helpers provide distribution-specific debug file discovery.
- Symfs support allows analysis against an alternate filesystem root.

## Risks
- The stored `build_id` pointer belongs to DWFL/module state and is valid only while `debuginfo` is alive.
- Error paths must close fds correctly depending on whether DWFL took ownership.
- Distro debuginfo lookup relies on DSO binary type naming conventions and build IDs.
- `debuginfo__get_text_offset()` returns success even if `.text` was not found after iterating relocations, leaving caller-side validation important.

## Test/Build Signals
- Build with `HAVE_LIBDW_SUPPORT`; header stubs cover the no-libdw configuration.
- Test binaries with separate Fedora/Ubuntu/OpenEmbedded/build-id debuginfo and fallback in-binary DWARF.
- Test kernel module text offset handling and debuginfod source lookup when enabled.
