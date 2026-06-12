# Research: sources/linux/tools/arch/x86/kcpuid/Makefile

## Purpose
The `kcpuid` Makefile builds and installs the x86 CPUID decoding utility and its CSV descriptor database.

## Important APIs/Data Structures
- Target `kcpuid` depends on `kcpuid.c`.
- `CFLAGS` starts with `-Wextra` and is extended with `-O2 -Wall -I../../../include`.
- `BINDIR ?= /usr/sbin` and `HWDATADIR ?= /usr/share/misc/` control install destinations.
- Pattern rule `%: %.c` compiles a single C source to an executable.
- `install` deploys `kcpuid` and `cpuid.csv`.

## Control Flow
`make kcpuid` compiles `kcpuid.c`. `make clean` removes the binary. `make install` creates binary and hardware-data directories, installs the executable mode `755`, and installs `cpuid.csv` mode `444`.

## Dependencies
- Requires a C compiler and GCC/clang-compatible `<cpuid.h>`.
- Uses Linux tools include path via `-I../../../include`.
- Runtime feature descriptions depend on `cpuid.csv`.

## Integration Points
- Directly supports the `kcpuid` utility in the same directory.
- Installs the CSV where `kcpuid.c` looks by default: `/usr/share/misc/cpuid.csv`.
- Can be invoked standalone from the x86 tools subtree.

## Risks
- Missing `cpuid.csv` reduces the tool to raw output or causes parse failure unless a fallback file exists.
- `override CFLAGS` may make packaging overrides less obvious.
- No automatic dependency tracking for `cpuid.csv` or headers.

## Test/Build Signals
- `make -C sources/linux/tools/arch/x86/kcpuid` should build the utility.
- `./kcpuid -r` can run without the CSV and is a useful smoke test.
- `./kcpuid -f ./cpuid.csv` validates the installed descriptor format.
