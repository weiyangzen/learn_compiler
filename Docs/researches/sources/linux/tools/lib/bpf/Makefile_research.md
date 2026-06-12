# Research: sources/linux/tools/lib/bpf/Makefile

## Purpose
This makefile builds, checks, installs, and cleans libbpf static/shared libraries, generated helper definitions, headers, and pkg-config metadata within the Linux tools tree.

## Important APIs/Data Structures
- Main outputs: `libbpf.a`, `libbpf.so.$(LIBBPF_VERSION)`, symlinks `libbpf.so` and `libbpf.so.$(LIBBPF_MAJOR_VERSION)`, `libbpf.pc`, and generated `bpf_helper_defs.h`.
- Version discovery parses `libbpf.map` for the newest `LIBBPF_x.y` symbol version.
- Separate object directories: `sharedobjs/` with `-DSHARED -fPIC`, and `staticobjs/`.
- Check targets compare global exported symbols against versioned dynamic symbols and verify `libbpf_version.h` matches the map.
- Install header list includes public libbpf/BPF program headers such as `bpf.h`, `libbpf.h`, `btf.h`, `bpf_helpers.h`, `bpf_tracing.h`, and `bpf_core_read.h`.

## Control Flow
1. Resolve `srctree`, include architecture and shared makefile helpers, and set include paths.
2. Generate `bpf_helper_defs.h` from `tools/include/uapi/linux/bpf.h` using `scripts/bpf_doc.py`.
3. Build shared and static libbpf object aggregates through the tools build system.
4. Link the shared object with ELF/zlib dependencies and version script; archive the static library.
5. Generate pkg-config metadata, run ABI/version checks, and install artifacts when requested.

## Dependencies
- Linux tools build system, `readelf`, `sed`, `awk`, `grep`, `sort`, `diff`, compiler, archiver, linker, and shell utilities.
- External link dependencies for shared libbpf: `libelf` and `zlib`.
- UAPI headers under `tools/include/uapi` and architecture includes under `tools/arch/$(SRCARCH)/include`.

## Integration Points
- Provides libbpf artifacts for perf, selftests, and external installation.
- ABI check ties exported `LIBBPF_API` symbols to `libbpf.map` versioning.
- `prefix`, `DESTDIR`, and `OUTPUT` support packaging and out-of-tree builds.

## Risks
- `CFLAGS` forcibly includes `-Werror`, so newer compiler warnings can fail builds.
- ABI/version checks depend on `readelf` output formatting and symbol visibility conventions.
- Header generation depends on `scripts/bpf_doc.py`; missing Python support or incompatible UAPI comments breaks the generated header.
- The makefile intentionally clears `MAKEOVERRIDES`, which can surprise callers expecting top-level CFLAGS propagation.

## Test/Build Signals
- `make -C tools/lib/bpf` should build library, pkg-config file, generated helper header, and run checks.
- `check_abi` must see equal global and versioned symbol counts.
- `check_version` must match major/minor versions between `libbpf.map` and `libbpf_version.h`.
- `make install_headers` should install both source and generated headers under `include/bpf`.
