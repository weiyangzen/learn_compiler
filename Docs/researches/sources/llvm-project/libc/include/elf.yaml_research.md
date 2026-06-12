# Research: sources/llvm-project/libc/include/elf.yaml

## Purpose
This YAML manifest describes the generated llvm-libc public header `elf.h`.

## Important APIs/Data Structures
It declares standards `svid`, types `Elf32_Addr`, `Elf32_Chdr`, `Elf32_Dyn`, `Elf32_Ehdr`, `Elf32_Half`, `Elf32_Lword`, `Elf32_Nhdr`, `Elf32_Off`, `Elf32_Phdr`, `Elf32_Rel`, `Elf32_Rela`, `Elf32_Shdr`, functions none declared directly, objects none declared directly, macros/enums `EI_NIDENT`, `EI_MAG0`, `EI_MAG1`, `EI_MAG2`, `EI_MAG3`, `EI_CLASS`, `EI_DATA`, `EI_VERSION`, `EI_OSABI`, `EI_ABIVERSION`, `EI_PAD`, `ELFMAG0`. Header template: `default generated template`.

## Control Flow
During CMake configuration, `add_header_macro`/`add_gen_header` consumes this manifest, combines it with any template, and emits a public header containing the listed declarations gated by standards metadata.

## Dependencies
Dependencies are not encoded directly as C/C++ includes here; they are provided by the surrounding `include/CMakeLists.txt` target for the same header and by any template named in `header_template`.

## Integration Points
The manifest is part of llvm-libc's generated-header pipeline, bridging declarative API metadata with concrete installed headers used by libc clients and implementation code.

## Risks
Manifest drift can omit declarations, attach them to the wrong standard, or require CMake dependencies that are not listed in the build file. Template-backed headers must keep placeholders aligned with generated public API insertion points.

## Test/Build Signals
Successful generated-header build is the first signal. Header tests should include the produced header under the intended standards modes and compile references to representative listed functions, types, macros, and objects.
