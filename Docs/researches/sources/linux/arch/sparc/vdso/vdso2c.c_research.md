# Research: sources/linux/arch/sparc/vdso/vdso2c.c

## Purpose
Implements the host-side `vdso2c` utility that turns linked SPARC vDSO ELF images into generated C objects or raw stripped `.so` outputs.

## Important APIs/Data Structures
- Main entry points: `main()`, `map_input()`, `go()`, and `fail()`.
- Important support macros: `GET_BE()`, `PUT_BE()`, the `ELF_BITS` dispatch wrappers, and the shared templates included from `vdso2c.h`.

## Control Flow
- `main()` parses the raw-input, stripped-input, and output paths, derives an output symbol name when generating C, mmaps both input files, and dispatches to the correct ELF-class handler.
- The file includes `vdso2c.h` twice with `ELF_BITS=64` and `ELF_BITS=32` to instantiate class-specific conversion helpers.
- `fail()` centralizes cleanup and error reporting, including unlinking partial outputs.

## Dependencies
- Built as a host tool, so it depends on host libc headers, Linux ELF definitions, and `tools/include` endianness helpers rather than kernel runtime APIs.

## Integration Points
- Invoked by the SPARC vDSO makefile to convert linked vDSO images into built-in kernel data objects or stripped `.so` payloads.

## Risks
- The tool validates deep ELF invariants, so any linker-script or image-layout change can fail here even if the ELF linked successfully.
- Because it writes generated source consumed by the kernel build, host-tool bugs propagate directly into the shipped vDSO image.

## Test/Build Signals
- Build signals are successful host compilation and successful conversion during the vDSO build rules.
- Runtime signal, from the kernel build perspective, is a generated `const struct vdso_image` with the expected data and size.
