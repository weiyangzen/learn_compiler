# Research: sources/linux/kernel/vmcore_info.c

## Purpose

`vmcore_info.c` builds and maintains vmcoreinfo metadata used by crash dump tools. It records kernel layout constants, symbols, structure sizes/offsets, crash time, build ID, and hardware error counters into an ELF note.

## Important APIs/Data Structures

- Global buffers: `vmcoreinfo_data`, `vmcoreinfo_size`, `vmcoreinfo_note`, and trusted `vmcoreinfo_data_safecopy`.
- `append_elf_note()` and `final_note()` construct ELF notes.
- `vmcoreinfo_append_str()` appends formatted metadata into the vmcoreinfo buffer.
- `crash_save_vmcoreinfo()` appends crash time and updates the note.
- `crash_update_vmcoreinfo_safecopy()` switches to a safe copy when provided.
- `hwerr_data[]` and `hwerr_log_error_type()` track recoverable hardware error counts/timestamps.
- `crash_save_vmcoreinfo_init()` allocates and populates metadata at init time.

## Control Flow

Initialization allocates the vmcoreinfo data and note buffers, emits OS release, build ID, page size, key symbols, memory model information, structure sizes/offsets, page flag values, free-list dimensions, log buffer information, optional kallsyms data, and architecture-specific metadata, then writes the ELF note. During a crash, `crash_save_vmcoreinfo()` optionally switches to the safe copy, appends `CRASHTIME`, and refreshes the note.

## Dependencies

The file depends on kexec/crash infrastructure, ELF note definitions, UTS release data, memory model configuration, page and zone structures, kallsyms internals, build IDs, memblock/vmalloc constants, and architecture hooks.

## Integration Points

Crash dump and kexec code consume `paddr_vmcoreinfo_note()` and the populated note. Architecture code may override `arch_crash_save_vmcoreinfo()` and `paddr_vmcoreinfo_note()`. Hardware error handlers can update `hwerr_data`.

## Risks

The metadata buffer is fixed-size and truncation only warns. Crash-time paths must avoid unsafe memory, hence the optional safe copy. Metadata must stay synchronized with kernel structure layout changes or dump tools will misinterpret vmcores.

## Test/Build Signals

Build with memory model variants, `CONFIG_KALLSYMS`, `CONFIG_MEMORY_FAILURE`, and architecture overrides. Runtime signals include successful allocation at `subsys_initcall`, complete vmcoreinfo note termination, crash dump tools reading expected offsets, and `WARN_ONCE` if metadata exceeds `VMCOREINFO_BYTES`.
