# Research: sources/libunwind/include/remote/freebsd-elf_common.h

## Purpose
Provides a vendored copy of FreeBSD's architecture-neutral ELF constants, note layout, and metadata encodings for libunwind's remote-ELF parsing paths. It acts as a foundational compatibility header rather than implementing unwinding logic directly.

## Important APIs/Data Structures
- `Elf_Note` defines the fixed header for entries in `.note` sections.
- `IS_ELF(ehdr)` validates the `e_ident` magic bytes.
- Large macro families define ELF identity indexes (`EI_*`), file classes (`ELFCLASS*`), endianness (`ELFDATA*`), OS ABI values (`ELFOSABI_*`), object types (`ET_*`), machine IDs (`EM_*`), section indexes/types/flags (`SHN_*`, `SHT_*`, `SHF_*`), program headers (`PT_*`, `PF_*`), dynamic tags (`DT_*`), notes (`NT_*`), and symbol binding information (`STB_*`).

## Control Flow
There is no runtime control flow. Consumers include the header and use the macro tables to decode ELF headers, sections, notes, and dynamic metadata while traversing remote images.

## Dependencies
- Requires fixed-width integer types such as `uint32_t` to be available through prior includes in the including translation unit.
- Conceptually pairs with other remote ELF wrappers such as `remote/elf.h`, `remote/freebsd-elf32.h`, and `remote/freebsd-elf64.h`.

## Integration Points
- Remote address-space and ELF-image code can use these constants to classify binaries before locating unwind sections.
- Architecture-specific unwind table discovery depends indirectly on correct `EM_*`, `PT_*`, `SHT_*`, and `DT_*` definitions.
- Core-file and note parsing paths depend on `Elf_Note` and `NT_*` values.

## Risks
- The file is a frozen copy from an older FreeBSD source snapshot, so newer ELF constants may be absent.
- It is very macro-heavy; name collisions or divergent definitions versus host system headers are possible.
- It assumes integer typedefs are already in scope, which can make include ordering significant.

## Test/Build Signals
- Build success depends on code compiling cleanly anywhere this header substitutes for platform ELF headers.
- Useful validation signals are successful parsing of 32-bit and 64-bit remote ELF images and correct identification of note/program/section types in unwind discovery tests.
