# Research: sources/linux/tools/include/nolibc/Makefile

## Purpose

The nolibc `Makefile` installs and validates the standalone nolibc header set. It prepares a sysroot containing multi-architecture nolibc headers and can optionally install kernel UAPI headers for standalone use.

## Important APIs/Data Structures

Important variables are `srctree`, `ARCH`, `SUBARCH`, `OUTPUT`, `architectures`, `arch_files`, `all_files`, `CFLAGS_s390`, and `CFLAGS`. Targets include `all`, `install`, `help`, `headers`, `headers_standalone`, `headers_check`, and `clean`.

## Control Flow

The makefile includes `../../scripts/Makefile.include`, infers `srctree` from the current directory, derives `ARCH` from `scripts/subarch.include` if not supplied, and defaults `OUTPUT` to the nolibc directory. `headers` creates `$(OUTPUT)sysroot/include` and copies all architecture and common headers with parent paths. `headers_standalone` invokes kernel `headers_install`. `headers_check` compiles each header twice with `-nostdinc -fsyntax-only`.

## Dependencies

It depends on the Linux scripts make infrastructure, kernel headers installation target, `cp --parents`, `mkdir`, `$(CC)`, optional clang cross flags, and the complete list of nolibc headers referenced in `all_files`.

## Integration Points

This is the entry point for `make nolibc_<target>` from `tools` and for direct use inside `tools/include/nolibc`. It integrates nolibc with bare-metal compiler sysroot preparation and header self-checks.

## Risks

The copy step assumes GNU `cp --parents`. Header lists must stay complete as nolibc adds files. Cross-architecture checks depend on matching compiler flags, especially `CFLAGS_s390 := -m64`.

## Test/Build Signals

Signals include `make headers` producing the expected sysroot, `make headers_standalone` installing UAPI headers, `make headers_check` compiling every listed header with `-Wall -Werror`, and `make clean` removing the generated sysroot.
