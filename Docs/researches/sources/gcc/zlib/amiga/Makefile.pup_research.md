# Research: sources/gcc/zlib/amiga/Makefile.pup

## Purpose
`Makefile.pup` is an Amiga powerUP-specific build script for producing a zlib static library and two test/demo executables with the SAS/C PPC toolchain. It adapts zlib's portable C sources to a PowerPC AmigaOS environment rather than changing compression behavior itself.

## Important APIs/data structures
- Key build variables define the toolchain contract:
  `LIBNAME=libzip.a`, `CC=scppc`, `AR=ppc-amigaos-ar cr`, `RANLIB=ppc-amigaos-ranlib`, `LD=ppc-amigaos-ld -r`, `LDLIBS=LIB:scppc.a LIB:end.o`.
- `OBJS` is the core library object list and includes checksum, compression, decompression, gzip wrapper, and utility sources such as `adler32.o`, `compress.o`, `deflate.o`, `inflate.o`, and `zutil.o`.
- `TEST_OBJS` tracks `example.o` and `minigzip.o`, though the variable is informational because targets enumerate those outputs directly.
- Dependency declarations at the bottom encode header-level relationships for `make depend` style maintenance.

## Control flow
- Default target `all` builds `example` and `minigzip`, which implies the static library must be built first.
- `$(LIBNAME)` archives all zlib object files and then runs `ranlib` non-fatally (`-$(RANLIB)`), tolerating platforms where indexing may not be required.
- `example` and `minigzip` link with `LIB:c_ppc.o`, their object file, the zlib archive, and platform runtime libraries.
- `check` aliases to `test`; `test` runs `example` and pipes `hello world` through `minigzip | minigzip -d`, giving a simple smoke test for compression/decompression on the target system.
- Cleanup removes objects, binaries, the archive, and `foo.gz`. Packaging targets `zip` and `tgz` generate source distributions from a parent directory layout.

## Dependencies
- Depends on SAS/C PowerPC compiler/linker tools and Amiga cross-binutils named explicitly in variables.
- Requires Amiga path conventions such as `LIB:` and helper objects `c_ppc.o`, `scppc.a`, and `end.o`.
- Source/header dependencies reference the broader zlib source set outside this file, especially `zlib.h`, `zconf.h`, `zutil.h`, `gzguts.h`, `inflate.h`, `inftrees.h`, and `trees.h`.

## Integration points
- Serves as a platform-specific alternative to the generic Unix makefiles distributed with zlib.
- Builds the same functional library objects used on other targets, so it integrates at the distribution/build layer rather than altering the runtime API.
- The `test` target integrates with zlib's sample programs `example` and `minigzip`, which are common validation points across ports.

## Risks
- `LIBNAME` is `libzip.a`, which differs from the more typical `libz.a`; scripts or consumers expecting the canonical archive name may need adjustment.
- Toolchain and runtime library names are highly environment-specific, so portability outside the intended Amiga powerUP setup is minimal.
- `ranlib` failure is ignored, which is pragmatic for some toolchains but can hide archive-index problems on others.
- Packaging targets assume a specific repository layout and external tools (`zip`, `tar`) that may not exist on the target host.

## Test/build signals
- Positive signal: explicit `test` recipe exercises both a sample binary and a round-trip gzip pipeline.
- Dependency lists at the bottom indicate the maintainer expected incremental rebuild correctness to matter on this platform.
- No install target is present, so this file is oriented toward local build/validation rather than system-wide deployment.
- Successful generation of `example`, `minigzip`, and `libzip.a` is the main build-health indicator for this Makefile.
