# Research: sources/gperf/autogen.sh

## Purpose
`autogen.sh` is the maintainer bootstrap script that reconstructs omitted generated files, optionally refreshes gnulib imports, and leaves the tree ready for `./configure`.

## Important APIs/Data Structures
The script exposes one option, `--skip-gnulib`, and otherwise uses shell variables such as `skip_gnulib`, `GNULIB_SRCDIR`, `GNULIB_TOOL`, and `GNULIB_MODULES`.
The gnulib module list is hard-coded: `filename`, `getopt-gnu`, `map-c++ hash-map`, `read-file`, and `package-version`.

## Control Flow
The script parses `--skip-gnulib`, then either validates or discovers a gnulib checkout. If gnulib import is enabled, it verifies `gnulib-tool`, runs `--import` for the selected modules, copies several `build-aux` helper scripts, and makes them executable. It then delegates the actual autotools regeneration to `make -f Makefile.devel totally-clean all` and prints a final instruction to run `./configure`.

## Dependencies
It requires a POSIX shell, `make`, `Makefile.devel`, and either a `GNULIB_SRCDIR` checkout or a local `gnulib/` directory prepared by `autopull.sh`/`gitsub.sh`. The gnulib toolchain must provide `gnulib-tool` and the referenced modules/files.

## Integration Points
The script is the bridge between dependency acquisition (`autopull.sh` or a preexisting gnulib checkout) and local autotools regeneration.
Its copied helper files are later consumed by generated `configure` and `Makefile.in` logic throughout the repository.

## Risks
The bootstrap path is sensitive to gnulib checkout layout and tool availability.
The script rewrites imported files in place, so running it with an unexpected gnulib revision can change a broad set of build artifacts.
Failure handling is mostly stop-on-error; partial imports can leave the tree in a mixed state.

## Test/Build Signals
Successful `gnulib-tool --import` and `make -f Makefile.devel totally-clean all` execution are the primary bootstrap signals.
The header comment also encodes expected tool versions: autoconf 2.64..2.72 and automake 1.16.4..1.18.
