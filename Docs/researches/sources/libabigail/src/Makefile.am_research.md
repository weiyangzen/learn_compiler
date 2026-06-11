# Research: sources/libabigail/src/Makefile.am

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/src/Makefile.am`
- Purpose: Automake manifest for building the `libabigail.la` shared library and defining its compile/link settings.
- Important configuration: `lib_LTLIBRARIES=libabigail.la`; `VIZ_SOURCES` groups visualization sources; `libabigail_la_SOURCES` enumerates the core IR/comparison/reader/writer sources; optional `abg-ctf-reader.cc` and `abg-btf-reader.cc` are included behind `CTF_READER` and `BTF_READER`.
- Dependencies/integration: links with `$(DEPS_LIBS)` plus explicit `-lpthread`; uses `-Wl,--as-needed -no-undefined -version-info $(LIBABIGAIL_SO_CURRENT):...`; `AM_CPPFLAGS` injects `ABIGAIL_ROOT_SYSTEM_LIBDIR`, dependency flags, warnings, and source/build include roots.
- Risks/study notes: tightly coupled to Autotools/libtool conventions and GNU-ish linker behavior. Feature macros in the build must stay consistent with conditional source inclusion; otherwise declarations and implementations can diverge.
