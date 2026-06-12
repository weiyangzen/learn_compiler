# Research: sources/gcc/libstdc++-v3/include/Makefile.am

## Purpose
`include/Makefile.am` is the source automake description for building and installing the libstdc++ header tree. It defines which headers belong to each logical subset, how the build directory is populated with links and generated files, how host-specific headers such as `c++config.h` are synthesized, and how those artifacts are installed under the GCC include prefix.

## Important APIs and data structures
- Header-set variables partitioned by namespace and feature area: `std_headers`, `bits_headers`, `backward_headers`, `ext_headers`, `parallel_headers`, `c_base_headers`, `host_headers`, `pb_headers1..7`, plus freestanding/hosted split variables.
- Build coordination lists: `allstamped` for timestamp targets and `allcreated` for generated files such as `c++config.h`, `largefile-config.h`, thread headers, PCH outputs, and `bits/version.h`.
- Timestamp rules: `stamp-std`, `stamp-bits`, `stamp-backward`, `stamp-ext`, `stamp-host`, and similar section rules.
- Generated-header rules: `${host_builddir}/largefile-config.h`, `${host_builddir}/c++config.h`, `${host_builddir}/gthr*.h`.
- Install entrypoints: `install-data-local` and `install-headers`.

## Control flow
The file first enumerates header inventories. Many lists are conditional on `GLIBCXX_HOSTED`, so freestanding builds only expose the minimal C++ runtime surface while hosted builds add I/O, locale, containers, extensions, backward-compatibility headers, policy-based data structures, debug headers, and parallel-mode headers.

The build phase is driven by `all-local: ${allstamped} ${allcreated}`. Each `stamp-*` rule ensures the relevant build subdirectory exists, then symlinks or copies the declared source headers into the build tree and drops a stamp file so later phases can depend on a coarse-grained section rather than thousands of individual headers. `stamp-pb` is special because it must recreate nested `ext/pb_ds` directory structure and therefore splits an unwieldy header list into seven chunks to avoid host/make command-line limits.

Host-specific generation happens after the static header tree exists. `largefile-config.h` extracts a small subset of large-file defines from `config.h`. `c++config.h` is synthesized by applying a long `sed` program to the template `include/bits/c++config`, injecting datestamp, release, namespace-version, visibility, extern-template, ABI, allocator, float128, and long-double compatibility state, then appending renamed `config.h` macros under `_GLIBCXX_*`. Thread headers are similarly rewritten copies of `libgcc` headers. Optional precompiled headers are built from generated sources when `GLIBCXX_BUILD_PCH` is enabled.

Installation is centralized in `install-headers`, which creates destination directories and installs each logical header set into the final `gxx_include_dir`, including nested `pb_ds` trees and host-specific headers under `host_installdir`.

## Dependencies
- Consumes many `@...@` substitutions and conditionals produced by `configure.ac`.
- Reads the libstdc++ source tree under `include/`, GCC top-level files like `gcc/DATESTAMP` and `BASE-VER`, and thread headers from `libgcc/`.
- Uses automake helpers such as `$(LN_S)`, `$(STAMP)`, `$(INSTALL_DATA)`, `$(mkinstalldirs)`, and conditional blocks like `if GLIBCXX_HOSTED`.
- Depends on maintainer tools such as `autogen` for regenerating `bits/version.h`.

## Integration points
- Materializes the include tree that `configure.ac` explicitly triggers through `AC_CONFIG_COMMANDS([generate-headers], ...)`.
- Produces installed public headers and internal `bits/` headers consumed by the rest of libstdc++ and by external C++ users.
- Synthesizes `c++config.h`, which is the key ABI/configuration header included throughout the library.
- Bridges GCC `libgcc` thread abstractions into libstdc++ by rewriting and installing `gthr*.h`.
- Exposes backward headers, including `auto_ptr.h`, `binders.h`, `hash_fun.h`, and `hashtable.h`, only when the hosted build mode permits them.

## Risks
- The file is heavily order- and variable-driven; mistakes in header lists silently change the installed API surface.
- `c++config.h` generation is a long `sed` transformation over template and config output, so macro renames or formatting shifts can produce malformed configuration headers.
- `stamp-*` rules largely ignore symlink errors to tolerate parallel builds, which prevents hard failures for some inconsistent states.
- The split `pb_headers1..7` workaround signals platform command-length fragility; adding more headers without preserving that discipline can reintroduce build failures.

## Test/build signals
- `all-local` and `install-data-local` show this file is on the critical build/install path, not ancillary tooling.
- The explicit generation of `c++config.h`, thread headers, and precompiled headers demonstrates that successful builds require both source headers and configure-derived artifacts to line up.
- `MAINTAINER_MODE` regeneration for `bits/version.h` and the PCH rules indicate maintainers and release builds exercise additional branches beyond a minimal end-user install.
