# Research: sources/gcc/libgo/check-packages.txt

## Purpose

This file is a declarative allowlist of Go import paths whose package-level `/check` targets should run as part of `libgo` testing. It narrows `make check` and `make bench` to a curated subset of standard-library and toolchain-internal packages instead of attempting every package in the tree.

## Important APIs/data structures

- The sole data structure is a newline-delimited list of package import paths such as `archive/tar`, `crypto/tls`, `net/http`, `os/user`, `runtime`, `syscall`, and `cmd/go/internal/...`.
- Its effective API is textual consumption by `Makefile.in` through `TEST_PACKAGES = $(addsuffix /check,$(shell cat $(srcdir)/check-packages.txt))`.
- Package naming conventions matter: each line must correspond to a package for which `PACKAGE_template` can synthesize a matching `<package>/check` target.

## Control flow

There is no executable logic in the file itself. The control flow happens when `make` evaluates it: `cat` reads the file, `addsuffix` appends `/check` to each line, and the resulting target list drives `check-am` and `bench` in `Makefile.in`.

During `check-am`, make iterates those derived targets with `-k`, allowing later package checks to continue after failures. Each package test contributes `*-testsum` and `*-testlog` fragments that are later aggregated into `libgo.sum` and `libgo.log` by `check-tail`. Because this file is only the seed list, packages not named here are excluded from the default libgo check schedule even if they build successfully.

## Dependencies

- `Makefile.in` must define `TEST_PACKAGES` from this file and must have generated `/check` targets for each listed package.
- The package directories named here must exist within the libgo package inventories and be compatible with the current target OS/architecture selections.
- The surrounding test harness expects per-package check recipes to emit the `*-testsum` and `*-testlog` artifacts that `check-am` concatenates.

## Integration points

- Feeds directly into `make check` and `make bench` behavior for the `libgo` subtree.
- Must stay aligned with the package lists expanded by `PACKAGES`/`GOTOOL_PACKAGES`; if a listed package loses its generated `/check` target, the test build breaks.
- Includes both core standard-library packages and `cmd/go/internal/*`/`cmd/internal/*` entries, so it doubles as a statement of which toolchain-internal packages are expected to be testable inside the libgo build.

## Risks

- The file is manually curated, so it can drift behind package additions, removals, renames, or platform gating. That causes silent coverage gaps or overt missing-target failures.
- Some listed packages depend on `libgotool.a` or generated linkname/sysinfo files. If those integration paths regress, this file will expose the issue during `check` even though the text file itself is static.
- Because package selection is explicit rather than discovered, absence from this list can be mistaken for successful coverage when a package is actually untested.

## Test/build signals

- Successful evaluation means every listed line resolves to a valid `/check` target and participates in `check-am` without make reporting unknown targets.
- The breadth of entries across crypto, net, runtime, testing, and `cmd/go/internal/*` indicates the intended regression surface for default libgo testing.
- Failures in `libgo.sum`/`libgo.log` can often be traced back to packages named here, since this file defines the scheduled test subset.
- A package added to libgo but absent here is a coverage signal: it may build, but it is not part of the default package-check run.
