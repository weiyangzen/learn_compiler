# Research: sources/linux/tools/bootconfig/Makefile

## Purpose
This Makefile builds, tests, installs, and cleans the `bootconfig` userspace tool. The tool manipulates Linux bootconfig payloads in initrd images and can also parse standalone bootconfig files.

## Important APIs/Data Structures
Important variables include `bindir`, `srctree`, `LIBSRC`, `CFLAGS`, `ALL_TARGETS`, and `ALL_PROGRAMS`. `LIBSRC` points at `lib/bootconfig.c` and the shared kernel `include/linux/bootconfig.h`, while local include flags add `tools/bootconfig/include`.

## Control Flow
The default `all` target builds `$(OUTPUT)bootconfig` and then runs `test`. The binary target compiles `main.c` plus filtered C dependencies from `LIBSRC`. `test` invokes `./test-bootconfig.sh $(OUTPUT)`. `install` copies the binary to `$(DESTDIR)$(bindir)`, and `clean` removes object/output artifacts.

## Dependencies
It includes `../scripts/Makefile.include` and requires a C compiler, standard build variables such as `OUTPUT`, and the bootconfig library source under `$(srctree)/lib`. Runtime testing depends on the shell test script and common utilities such as `mktemp`, `dd`, `grep`, `diff`, and `awk`.

## Integration Points
The Makefile is the build entry for `sources/linux/tools/bootconfig`. It integrates local `main.c` with kernel bootconfig parsing code and the local tools shim header at `include/linux/bootconfig.h`.

## Risks
`all` always depends on `test`, so environments lacking shell utilities or writable temp space may fail builds after compilation. `srctree` inference assumes the tools directory layout. The compile rule uses `$(filter %.c,$^)`, so header prerequisites do not become compiler inputs.

## Test/Build Signals
Success is a built `$(OUTPUT)bootconfig` binary and `test-bootconfig.sh` reporting all tests passed. `make clean` should remove generated objects and the binary without touching sources.
