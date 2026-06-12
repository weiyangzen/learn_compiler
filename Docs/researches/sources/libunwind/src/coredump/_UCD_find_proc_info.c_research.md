# Research: sources/libunwind/src/coredump/_UCD_find_proc_info.c

## Purpose
Connects the coredump context to libunwind’s generic unwind-table search logic, caching and reusing unwind metadata for addresses inside the loaded core image.

## Important APIs/Data Structures
Exports `_UCD_find_proc_info()`. The helper `get_unwind_info()` manages `ui->edi`, including `di_cache`, `di_debug`, and optionally `ktab` on IA-64.

## Control Flow
`get_unwind_info()` first checks whether the target IP is already covered by cached unwind ranges. If not, it clears the cached ELF mapping, invalidates `ui->edi`, maps the ELF image that contains the IP, resolves the associated backing file, and runs `tdep_find_unwind_table()`. `_UCD_find_proc_info()` then searches kernel, cache, ARM exidx, and debug unwind tables in order until it populates `unw_proc_info_t`.

## Dependencies
Depends on coredump ELF mapping, file-table lookup, target-specific `tdep_find_unwind_table()` / `tdep_search_unwind_table()`, and the generic `invalidate_edi()` machinery.

## Integration Points
This is the `.find_proc_info` callback in `_UCD_accessors`, so every DWARF step over a coredump flows through it.

## Risks
The file contains an explicit ownership workaround: it nulls `ui->edi.ei.image` before `invalidate_edi()` because that helper may unmap memory it does not own. That is a maintenance hazard and a likely source of subtle lifetime bugs.

## Test/Build Signals
Runtime signals include successful unwind-table discovery in both executable and shared-library ranges, cache hits across adjacent frames, and graceful `-UNW_ENOINFO` behavior for unmapped IPs.
