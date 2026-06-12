# Research: sources/libtool/cfg.mk

## Purpose
This maintainer makefile fragment centralizes syntax-check rules, release-announcement settings, copyright update behavior, and libtool-specific policy checks used by the project’s maintenance targets.

## Important APIs/data structures
- GNU make variables such as `update-copyright-env`, `announcement_Cc_`, `VC_LIST_ALWAYS_EXCLUDE_REGEX`, `local-checks-to-fix`, and `local-checks-to-skip`.
- Many `sc_*` targets define custom syntax checks consumed by the maintainer rules framework.
- Helper macro `_sc_search_regexp_or_exclude` encapsulates grep-based scans with in-file exclusions.

## Control flow
The file is declarative rather than imperative: it sets variables that alter the surrounding maintainer framework, then defines a series of phony-style `sc_*` targets. Each syntax-check target runs grep or sed probes against the version-controlled file set and aborts via `$(_sc_say_and_exit)` when a style or portability rule is violated. The checks cover shell quoting, test usage, sed delimiter choice, function-brace formatting, variable dereferencing, and similar repository conventions.

## Dependencies
- GNU make and the project’s maintainer include machinery (`maint.mk` conventions).
- Shell tools including `sed`, `grep`, `find`, and `date`.
- Repository variables such as `$(srcdir)`, `$(macro_dir)`, `$(VC_LIST_EXCEPT)`, and `$(_sc_search_regexp)`.

## Integration points
- Feeds maintainer targets like `syntax-check`, release announcement generation, and copyright updates.
- `configure.ac` exports `macro_dir` and related variables that this file expects.
- Several checks explicitly target `m4/libtool.m4`, shell scripts, and generated VCS ignore files.

## Risks
- The checks are regex-based and intentionally opinionated, so false positives are possible when code patterns evolve.
- Several rules encode portability folk wisdom; changing shell coding style without updating the checks will block maintainer workflows.
- It assumes the larger gnulib/maint.mk ecosystem is present.

## Test/build signals
- `syntax-check`-style failures from these `sc_*` rules are the primary signal.
- `update-release-year` mutates `m4/libtool.m4`, which is a maintenance-time build artifact update rather than a compile-time effect.
