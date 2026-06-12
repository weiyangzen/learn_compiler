# Research: sources/gcc/libstdc++-v3/src/c++11/Makefile.am

## Purpose
Defines the C++11 runtime convenience library build. It enumerates hosted and freestanding source sets, dual-ABI extras, explicit-instantiation units, and special compile rules needed before the parent `src` makefile links everything into `libstdc++`.

## Important APIs/data structures
- Primary target: `libc++11convenience.la`.
- Source partitions: `sources_freestanding`, `sources`, `cxx11_abi_sources`, `extra_string_inst_sources`, and `inst_sources`.
- Special compile rules for `hashtable_c++0x.cc`, `codecvt.cc`, `limits.cc`, `locale_init.cc`, and `localename.cc`.
- ABI rewrite helper `rewrite_ios_failure_typeinfo`.

## Control flow
- Always builds a no-install convenience library, then conditionally populates it with hosted-only runtime sources.
- Adds COW and shim sources only when `ENABLE_DUAL_ABI` is active.
- Adds explicit template instantiation files only when `ENABLE_EXTERN_TEMPLATE` is active.
- Forces `hashtable_c++0x.cc` to compile with `-fimplicit-templates`.
- Forces several Unicode/locale files, including `codecvt.cc`, to compile with `-fchar8_t`.
- Rebuild dependencies tie COW wrapper files to their shared implementation sources and route `cxx11-ios_failure` through an assembly rewrite step.

## Dependencies
- Automake/libtool, configure substitutions, and `fragment.am`.
- Host-specific source symlinks resolved from `$(OS_INC_SRCDIR)`, `$(CCTYPE_CC)`, and `$(BASIC_FILE_CC)`.
- Parent `src/Makefile.am` consumes the resulting convenience library.

## Integration points
- Direct build integration point for every listed `src/c++11/*.cc` file in this work item.
- Supplies `libc++11convenience.la` to `src/Makefile.am` via `libstdc___la_LIBADD`.

## Risks
- The source lists encode ABI policy as much as build structure; moving a file between normal, dual-ABI, or instantiation buckets can change exported symbol sets.
- Special flags like `-fchar8_t` are easy to overlook when adding related files.
- Symlinked host-specific sources mean the effective implementation varies by target even though the makefile is shared.

## Test/build signals
- Clear build signals are the explicit object rules for `codecvt.cc` and the COW/instantiation dependencies.
- A successful `libc++11convenience.la` build with dual ABI, extern templates, and char8_t-enabled files is the strongest local validation.
