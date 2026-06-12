# Research: sources/linux/tools/perf/util/genelf.c

## Purpose
`genelf.c` writes a minimal ELF image for JIT-generated code. It emits executable text, section/string/symbol tables, a GNU build-id note, optional unwind sections, and optional DWARF debug sections.

## Important APIs and Data Structures
- `jit_write_elf` is the public writer that takes an output fd, load address, symbol name, code bytes, optional debug entries, and optional unwinding data.
- Internal `Elf_Note`, `buildid_note`, `shd_string_table`, and `symtab` provide fixed note, section-name, and symbol-table content.
- `jit_add_eh_frame_info` adds `.eh_frame` and `.eh_frame_hdr` sections when unwinding data is provided.
- `blake2s_update_tagged` feeds tagged code/symtab/string data into build-id generation.

## Control Flow
`jit_write_elf` initializes libelf, creates the ELF header and one executable PT_LOAD segment, adds `.text`, hashes the code, optionally adds unwind sections, emits `.shstrtab`, `.symtab`, `.strtab`, computes and emits `.note.gnu.build-id`, and either delegates debug-section creation to `jit_add_debug_info` or calls `elf_update` itself. All error paths jump to cleanup, end the ELF object, and free the allocated symbol string table.

## Dependencies
The file depends on libelf, architecture/class/endian macros from `genelf.h`, BLAKE2s hashing, Linux compiler annotations, JIT dump structures, and optionally libdw/DWARF support for debug sections.

## Integration Points
Perf JIT dump processing can use this writer to materialize JIT code into ELF files with stable build IDs so symbolization and annotation can work. `genelf_debug.c` supplies optional DWARF sections under `HAVE_LIBDW_SUPPORT`.

## Risks
Section indexes and string-table offsets are hard-coded and depend on whether unwind/debug sections are present. The static `symtab` and `bnote` are mutated per call, so concurrent calls would share state. Build-id generation intentionally hashes selected inputs; adding sections without updating the hash policy may affect uniqueness expectations. Pointer arithmetic on `void *` for unwinding data relies on compiler extensions.

## Test and Build Signals
Build with libelf and, separately, with libdw enabled. Runtime validation should inspect generated ELF files with `readelf`, verify `.text`, `.symtab`, `.strtab`, build-id notes, unwind sections, and optional debug sections, and ensure symbolization works for JIT dumps.
