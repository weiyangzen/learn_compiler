# Research: sources/linux/tools/net/ynl/Makefile

## Purpose
This Makefile is the top-level build, clean, install, lint, schema-check, and test driver for the YNL tooling. It builds subdirectories and archives generated/user netlink objects into `libynl.a`.

## Important APIs/Data Structures
Key variables include `SUBDIRS = lib generated ynltool tests`, install paths (`prefix`, `libdir`, `includedir`), `SPECDIR`, and architecture-derived `libdir_relative`. The `libynl.a` target archives `lib/ynl.o` and `generated/*-user.o`.

## Control Flow
`all` builds subdirs and `libynl.a`. Subdirectory targets delegate to `$(MAKE) -C` when a Makefile exists. `clean`/`distclean` recurse into subdirs and remove local build artifacts. `install` installs the static library, headers, Python package, generated artifacts, and `ynltool`. `lint` runs `yamllint`, `schema_check` validates each YAML spec, and `run_tests` delegates to tests.

## Dependencies
It includes `../../scripts/Makefile.arch`, uses `ar`, `install`, `pip`, `make`, `yamllint`, and the local `pyynl/cli.py`. It depends on generated objects from the `generated` and `lib` subdirectories.

## Integration Points
This is the coordination point for YNL C library, generated protocol bindings, Python package, command-line tool, tests, and documentation/spec validation.

## Risks
`pip install --prefix=$(DESTDIR)$(prefix) .` runs during install and depends on Python packaging state. `schema_check` prints TAP-like output but does not explicitly aggregate a failing exit in the shell snippet.

## Test/Build Signals
`make -C sources/linux/tools/net/ynl` should build `libynl.a`. `make run_tests`, `make lint`, and `make schema_check` are the main validation signals.
