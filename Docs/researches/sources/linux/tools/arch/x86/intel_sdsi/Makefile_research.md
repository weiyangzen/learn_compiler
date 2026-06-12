# Research: sources/linux/tools/arch/x86/intel_sdsi/Makefile

## Purpose
The `intel_sdsi` Makefile builds and installs the Intel On Demand provisioning tool from `intel_sdsi.c`.

## Important APIs/Data Structures
- Target `intel_sdsi` depends on `intel_sdsi.c`.
- `CFLAGS` starts with `-Wextra` and is extended with `-O2 -Wall`.
- `BINDIR ?= /usr/sbin` controls install destination.
- Pattern rule `%: %.c` invokes `$(CC) $(CFLAGS) -o $@ $< $(LDFLAGS)`.
- `clean` removes the binary, and `install` installs it with mode `755`.

## Control Flow
`make intel_sdsi` compiles the C file through the generic pattern rule. `make clean` deletes the output binary. `make install` creates the destination directory and installs the built binary under `$(DESTDIR)$(BINDIR)`.

## Dependencies
- Requires a C compiler, libc headers, and sysfs-related userspace headers included by `intel_sdsi.c`.
- Relies on make variables `CC`, `CFLAGS`, `LDFLAGS`, `DESTDIR`, and `BINDIR`.

## Integration Points
- Used by the Linux tools build flow or direct invocation in `tools/arch/x86/intel_sdsi`.
- Installs an administrative tool into `/usr/sbin` by default.
- The binary interacts with `/sys/bus/auxiliary/devices/intel_vsec.sdsi.*` at runtime.

## Risks
- No explicit dependency tracking for headers beyond the source file.
- `override CFLAGS` can surprise callers expecting to replace warning or optimization flags.
- Install path defaults to a privileged system directory.

## Test/Build Signals
- `make -C sources/linux/tools/arch/x86/intel_sdsi` should produce `intel_sdsi`.
- Warning-free compilation under `-Wall -Wextra` is the primary static signal.
- Runtime testing requires supported Intel On Demand sysfs devices.
