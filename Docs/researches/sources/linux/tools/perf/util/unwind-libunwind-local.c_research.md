# Research: sources/linux/tools/perf/util/unwind-libunwind-local.c

## Purpose
Implements local libunwind support, including ELF unwind table discovery and perf-sample-backed register/memory accessors.

## Important APIs/Data Structures
- Primary symbols visible in this file: unwind_info, perf_sample, machine, thread, table_entry, eh_frame_hdr, read_unwind_spec_eh_frame_maps_cb_args, dso, addr_location, map, stack_dump, unwind_entry, unwind_libunwind_ops, UNW_OBJ(), __dw_read_encoded_value(), elf_section_address_and_offset(), elf_section_offset(), elf_base_address().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It locates .eh_frame_hdr/.eh_frame/.debug_frame data, prepares map access, supplies libunwind callbacks for memory/registers/proc info, walks frames, and returns architecture ops.

## Dependencies
- Direct includes observed in the file: <elf.h>, <errno.h>, <gelf.h>, <fcntl.h>, <inttypes.h>, <string.h>, <unistd.h>, <sys/mman.h>, <linux/list.h>, <libunwind.h>, <libunwind-ptrace.h>, "callchain.h", "thread.h", "session.h", "perf_regs.h", "unwind.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Uses libunwind, libunwind-ptrace, ELF/GElf, maps, DSOs, perf_regs, threads, sessions, and callchain callbacks.

## Risks
ELF section parsing, file descriptor lifetime, register numbering, remote memory reads, and unsupported unwind encodings can fail selectively by architecture.

## Test/Build Signals
- Build with libunwind and test DWARF callchains for PIE/non-PIE, stripped, debuginfo, vdso, and deep-stack workloads.
- Review build matrix coverage because this file contains preprocessor-gated paths.
