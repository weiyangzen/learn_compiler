# Research: sources/gcc/zlib/win32/Makefile.msc

## Purpose
This makefile is the Microsoft Visual C/NMAKE build path for zlib on Win32. It produces a static library, an official-style DLL plus import library, and both static-linked and DLL-linked sample executables.

## Important APIs/Data Structures
Important build interfaces are `STATICLIB`, `SHAREDLIB`, `IMPLIB`, `CC`, `LD`, `AR`, `RC`, `CFLAGS`, `WFLAGS`, `LDFLAGS`, and the core object list `OBJS`. The main targets are `all`, the three library artifacts, `example.exe`, `minigzip.exe`, `example_d.exe`, `minigzip_d.exe`, `test`, `testdll`, and `clean`.

## Control Flow
`nmake` compiles top-level sources and test sources through directory-specific inference rules, archives `zlib.lib`, links `zlib1.dll` from the object files, definition file, and Windows resource, and lets the import library `zdll.lib` be emitted by the linker. It then links static and dynamic sample binaries and conditionally embeds manifests with `mt`. The test targets run the examples and a `minigzip` pipeline, while `clean` deletes the full set of binary, debug, and manifest artifacts.

## Dependencies
This build depends on the MSVC toolchain (`cl`, `link`, `lib`, `rc`, optionally `mt`) and on `win32/zlib.def` plus `win32/zlib1.rc`. It also references optional MASM-based assembly acceleration sources under `contrib/masmx64` and `contrib/masmx86` in the dependency section, though they are not added to `OBJS` by default here.

## Integration Points
This is the canonical Visual C build definition for the Windows port. It connects the public zlib sources, the Windows definition/resource files, and the sample programs into the exact artifact set described by the Windows packaging docs.

## Risks
The build assumes MSVC runtime flags `-MD` and explicit linker behavior compatible with the official DLL policy; changes here can break ABI expectations. Manifest embedding is conditional, so toolchain differences can change the final binary makeup. Optional assembly sources listed only as dependencies could confuse maintainers about whether accelerated paths are active.

## Test/Build Signals
Expected signals are successful creation of `zlib.lib`, `zlib1.dll`, `zdll.lib`, and all four sample executables. `test` validates the static path, `testdll` validates the import-library path, and successful manifest embedding indicates a more complete Windows packaging build.
