# Research: sources/linux/tools/power/x86/x86_energy_perf_policy/Makefile

## Purpose
This Makefile builds, installs, cleans, and snapshots the `x86_energy_perf_policy` userspace utility. It supports normal in-tree tool builds and an `O=` output directory, and it can package a self-contained snapshot with copied headers for standalone distribution.

## Important APIs/Data Structures
The main variables are `CC`, `BUILD_OUTPUT`, `PREFIX`, `DESTDIR`, `DAY`, and `SNAPSHOT`. `CFLAGS` is extended with optimization, warnings, `../../../include`, `_FORTIFY_SOURCE=2`, and an `MSRHEADER` define pointing at `arch/x86/include/asm/msr-index.h`. The snapshot target emits replacement `bits.h` and `build_bug.h` compatibility headers.

## Control Flow
The default binary target depends on `x86_energy_perf_policy.c` and is built by the generic `%: %.c` rule into `$(BUILD_OUTPUT)`. `clean` removes the output binary. `install` creates binary and manpage destinations. `snapshot` builds the tool, copies source/manpage files into a dated directory, rewrites the MSR header include assumptions, creates compatibility headers, writes a snapshot Makefile, and archives the directory.

## Dependencies
It depends on a C compiler, kernel tool include paths, the x86 MSR index header, standard install utilities, `sed`, and `tar`. Cross compilation flows through `CROSS_COMPILE`.

## Integration Points
Kernel build integration comes from relative include paths and the `MSRHEADER` macro consumed by the C source. Install integration places the tool in `$(PREFIX)/bin` and the manpage in `$(PREFIX)/share/man/man8`.

## Risks
The snapshot recipe relies on fragile text substitutions and local relative paths. `BUILD_OUTPUT` defaults to the source directory, so accidental in-tree artifacts are expected unless `O=` is supplied.

## Test/Build Signals
Successful build produces `$(BUILD_OUTPUT)/x86_energy_perf_policy`. Snapshot success produces `x86_energy_perf_policy-YYYY.MM.DD.tar.gz`. Warnings are treated only through `-Wall`, not `-Werror`.
