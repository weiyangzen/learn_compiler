# Research: sources/linux/tools/bpf/resolve_btfids/Makefile

## Purpose
This Makefile builds the host-side `resolve_btfids` utility used to resolve and patch BTF ID symbols. It also prepares local static libbpf and libsubcmd dependencies for the tool.

## Important APIs/Data Structures
Important variables include `srctree`, `OUTPUT`, `BPFOBJ`, `SUBCMDOBJ`, `BINARY`, and `BINARY_IN`. Build flags are collected in `HOSTCFLAGS_resolve_btfids`, while `LIBELF_LIBS` and `ZLIB_LIBS` are discovered through `pkg-config` with fallbacks.

## Control Flow
The default `all` target builds `$(BINARY)`. `prepare` builds libbpf and libsubcmd outputs. `$(BINARY_IN)` invokes the kernel tools build system for the local object, and `$(BINARY)` links it with libbpf, libsubcmd, libelf, and zlib. `clean` removes generated objects, dependency files, prepared libraries, and the binary.

## Dependencies
It depends on `../../scripts/Makefile.include`, `../../scripts/Makefile.arch`, the tools build system, host compiler/linker/ar variables, libelf, zlib, tools/lib/bpf, and tools/lib/subcmd.

## Integration Points
The Makefile is the build bridge between `main.c`, libbpf, libsubcmd, and the broader kernel tools build infrastructure. It exports build variables expected by `tools/build/Makefile.include`.

## Risks
Host-vs-target toolchain confusion is avoided through `HOST_OVERRIDES`; changing those can break cross builds. Static linking depends on correct libelf/zlib discovery. `OUTPUT` defaults into the source tree's tool output path and must be handled carefully by out-of-tree builds.

## Test/Build Signals
`make -C tools/bpf/resolve_btfids` should produce `resolve_btfids`. `make clean` should remove generated artifacts. Missing libelf or zlib development packages are the likely build failures.
