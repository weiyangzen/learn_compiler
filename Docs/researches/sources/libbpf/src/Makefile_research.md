# Research: sources/libbpf/src/Makefile

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/src/Makefile`
Purpose: build/install recipe for libbpf static and shared libraries plus pkg-config metadata and headers. It is the primary build configuration for `sources/libbpf/src`.

Important symbols/configuration: version variables (`LIBBPF_MAJOR_VERSION=1`, `MINOR=8`, `PATCH=0`), ABI map consistency check against `libbpf.map`, override helper `allow-override`, tool variables `CC`, `LD`, `PKG_CONFIG`, include paths, shared/static object dirs, object list `OBJS`, install destinations (`PREFIX`, `LIBDIR`, `INCLUDEDIR`, `UAPIDIR`), and `BUILD_STATIC_ONLY` gating for shared library generation. Targets build `libbpf.a`, symlinked `libbpf.so*`, `libbpf.pc`, install headers/UAPI headers/pkgconfig, and cleanup/tags/cscope helpers.

Dependencies/integration: prefers `pkg-config` for `libelf` and `zlib` flags, otherwise falls back to `-lelf -lz`. The object list shows the core compilation units that make up libbpf, including BTF, linker, netlink, ELF, CO-RE, USDT, and feature handling.

Risks/study notes: the release version is enforced against the symbol version script, so mismatched release metadata fails the build early. Shared builds add `-fPIC -fvisibility=hidden -DSHARED`; consumers debugging symbol export issues should inspect this plus `libbpf.map`. Installation deliberately excludes UAPI headers from the default `install` target because another package may own them.
