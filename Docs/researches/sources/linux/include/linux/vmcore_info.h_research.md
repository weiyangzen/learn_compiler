# Research: sources/linux/include/linux/vmcore_info.h

## Purpose
This header defines the metadata interface used to build VMCOREINFO notes for crash dumps. It provides note sizing constants, crash note storage declarations, append helpers, and macros for recording kernel symbols, sizes, offsets, config values, build IDs, and page size into the vmcore metadata area.

## Important APIs/data structures
- `CRASH_CORE_NOTE_*` and `VMCOREINFO_*` constants compute ELF note sizes and names.
- `typedef u32 note_buf_t[...]` defines per-CPU crash note storage units, exposed as `crash_notes`.
- APIs include `crash_update_vmcoreinfo_safecopy()`, `crash_save_vmcoreinfo()`, `arch_crash_save_vmcoreinfo()`, `vmcoreinfo_append_str()`, `paddr_vmcoreinfo_note()`, `append_elf_note()`, and `final_note()`.
- Macros such as `VMCOREINFO_SYMBOL`, `VMCOREINFO_STRUCT_SIZE`, `VMCOREINFO_OFFSET`, `VMCOREINFO_NUMBER`, and `VMCOREINFO_CONFIG` serialize structured metadata as strings.
- `hwerr_log_error_type()` is available only with `CONFIG_VMCORE_INFO`.

## Control flow
Kernel crash setup code appends metadata strings into `vmcoreinfo_data`, wraps them in ELF notes, and exposes the physical note address to crash dump consumers. Architecture code can add arch-specific metadata through `arch_crash_save_vmcoreinfo()`. On crash, per-CPU notes and VMCOREINFO notes are consumed by the capture kernel.

## Dependencies
The header includes linkage, ELF core definitions, ELF types, and UAPI vmcore definitions. It references `vmlinux_build_id`, ELF note structures, `struct elf_prstatus`, and hardware error enums supplied elsewhere.

## Integration points
Kdump, `/proc/vmcore`, makedumpfile, and crash analysis tools depend on the emitted symbol/offset/size records. Architecture crash code integrates by contributing additional VMCOREINFO records before the dump is finalized.

## Risks
Incorrect size or offset metadata breaks post-crash analysis even if the dump is captured. `VMCOREINFO_BYTES` is page-sized, so excessive appended strings risk truncation in implementation code. Build ID formatting assumes a 20-byte ID through `static_assert`.

## Test/build signals
Build with and without `CONFIG_VMCORE_INFO`, and with kexec/kdump support. Runtime signals include a generated vmcore containing a valid VMCOREINFO note, correct OS release/build ID fields, and crash tooling successfully resolving kernel structure offsets.
