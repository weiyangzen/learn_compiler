# Research: sources/linux/tools/perf/util/symbol-minimal.c

## Purpose
Provides a reduced symbol implementation for builds without full libelf support. It can open files, detect ELF class, and read build IDs from PT_NOTE/sysfs notes, but most advanced symbol loading and kcore functionality is stubbed.

## Important APIs/data structures
Implements `filename__read_build_id`, `sysfs__read_build_id`, `symsrc__init`, `symsrc__destroy`, `symsrc__possibly_runtime`, `symsrc__has_symtab`, `dso__type_fd`, `dso__load_sym`, and stub versions of debuglink, PLT, maps, kcore, ELF init, and section probing helpers.

Internal helpers include `check_need_swap`, `read_build_id`, `fd__is_64_bit`, and local ELF header/program-header parsing.

## Control flow
`filename__read_build_id` opens a regular ELF file, reads the ELF identification and header, handles byte swapping, scans program headers for PT_NOTE segments, and calls `read_build_id`. `symsrc__init` just opens the file and records name/fd/type. `dso__load_sym` records 32/64-bit state and build ID but does not populate symbol tables.

## Dependencies
Depends on `dso.h`, `symbol.h`, `symsrc.h`, Linux zalloc, internal file helpers, ELF headers, byte swapping, and POSIX file APIs.

## Integration points
Used as the fallback provider for functions declared in `symbol.h` and `symsrc.h` when full ELF support is unavailable. It allows perf to retain limited DSO identity/build-id behavior even though symbol resolution is largely unavailable.

## Risks
Most advanced APIs return failure or false, so callers must tolerate missing symbols, missing debuglinks, no file maps, and no kcore extraction. There is a duplicated function signature line around `symsrc__possibly_runtime` in the source, which would be a direct build risk if present in the compiled file as shown. The 32-bit byte-swap path assigns `p_filesz` from swapped `p_offset`, which looks suspicious and may break cross-endian build-id reads.

## Test/build signals
Build coverage should include the no-libelf configuration. Runtime checks should cover build-id extraction from 32-bit, 64-bit, and cross-endian ELF notes, sysfs notes, invalid files, and callers falling back cleanly when symbol tables are unavailable.
