# Research: sources/linux/arch/sparc/vdso/vdso2c.h

## Purpose
Provides the templated ELF-walking conversion logic that `vdso2c.c` instantiates for both 32-bit and 64-bit SPARC vDSO images.

## Important APIs/Data Structures
- Templated function: `BITSFUNC(go)()`.
- Important data it inspects: ELF headers, program headers, dynamic table entries, section headers, and the final emitted `const struct vdso_image <name>_builtin` structure.

## Control Flow
- The helper verifies that the image has exactly one `PT_LOAD`, that load offsets and sizes are well-formed, and that the dynamic table contains no relocations.
- It then finds the symbol table, optionally writes the raw stripped image directly, or emits generated C that contains an aligned `raw_data[]` byte array and a `vdso_image` descriptor.

## Dependencies
- Included from `vdso2c.c` with different `ELF_BITS` settings; relies on the endianness helpers and `fail()` from the parent translation unit.

## Integration Points
- This file is the conversion engine behind the host tool that packages SPARC vDSO images for kernel inclusion.

## Risks
- The checks here encode the assumptions the runtime vDSO mapping code depends on, so relaxing or breaking them can create images that build but fail in user space.
- It also hardcodes the 8192-byte page alignment used by SPARC vDSO images.

## Test/Build Signals
- Build signal is successful generation of both 32-bit and 64-bit built-in image objects from their linked ELF inputs.
