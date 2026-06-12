# Research: sources/linux/tools/kvm/kvm_stat/Makefile

## Purpose
This Makefile builds and installs the `kvm_stat` manual page and script for KVM statistics tooling.

## Important APIs/Data Structures
Targets include `all`, pattern rule `%.1: %.txt`, `clean`, `man`, `install-man`, `install-tools`, and `install`. Variables define install locations (`BINDIR`, `MANDIR`, `MAN1DIR`), the manpage source/output, `A2X`, and `a2x_path`.

## Control Flow
The default `all` target builds `man`. The pattern rule invokes `a2x --doctype manpage --format manpage` on `kvm_stat.txt` if asciidoc is available. Install targets create destination directories and copy the generated manpage and executable script.

## Dependencies
It includes `../../scripts/Makefile.include` and `../../scripts/utilities.mak`, and requires `a2x` from asciidoc for manpage generation.

## Integration Points
It integrates with the Linux tools build/install conventions and installs the Python `kvm_stat` script under the selected binary directory.

## Risks
If `a2x` is unavailable, manpage builds fail with an explicit error. `install-tools` installs to `$(TARGET)`, so callers must ensure `TARGET` is set consistently by the outer tools build.

## Test/Build Signals
Useful signals are `make man`, `make clean`, and staged `make install INSTALL_ROOT=... TARGET=kvm_stat`. Failure to find asciidoc is an expected dependency signal.
