# Research: sources/gcc/libgo/go/regexp/testdata/testregex.c

## Purpose
This file is a full regex test harness, not a unit under test. It reads tab-delimited regex specifications from standard input or named files, executes `regcomp`, `regexec`/`regnexec`, and related helpers, and reports mismatches, unsupported features, and summary statistics. It exists to validate a regex implementation across a large compatibility matrix.

## Important APIs/Data Structures
- Core libc regex APIs: `regcomp`, `regexec`, `regnexec`, `regfree`, `regerror`.
- Optional discipline hooks under `REG_DISCIPLINE`: `compf`, `execf`, `resizef`, with `Disc_t` carrying `regdisc_t`, an ordinal counter, and a string stream.
- Global `state` structure tracks file name, line number, counts for passed/errors/ignored/signals, current locale state, `NOMATCH`, extraction state, and optional discipline/stack resources.
- Parsing helpers:
  - `getline` reads arbitrarily long logical input lines.
  - `extract` parses spec fields and expected match layouts.
  - `expand` applies brace-style substitutions.
  - `escape` decodes C-style escapes in fields.
- Reporting helpers:
  - `report`, `error`, `bad`, `note`, `matchprint`, `matchcheck`.
- Signal handling helpers:
  - `gotcha`, `sigunblock`, `catchfree`.

## Control Flow
`main` parses CLI flags, opens each input file, emits a banner and unsupported-feature notes, optionally installs signal handlers, then processes input line by line. For each non-comment test specification it:
1. Splits the tab-delimited fields.
2. Interprets field 1 as regex flavor, execution flags, control directives, and harness modifiers.
3. Applies control directives such as locale changes, conditional output, and block skipping.
4. Compiles the pattern with `regcomp`.
5. Executes the regex with `regexec` or `regnexec` unless compilation was expected to fail.
6. Compares actual match arrays and error codes against the encoded answer field.
7. Optionally repeats successful tests under `REG_NOSUB`.
8. Updates pass/error/warning/ignored/signal counters and prints detailed failures or summary output.

The harness is deliberately defensive: it can catch crashes, detect match-array overruns, validate submatch offsets, and continue after some classes of failure.

## Dependencies
- Standard headers: `stdio.h`, `regex.h`, `ctype.h`, `setjmp.h`, `signal.h`, `string.h`, `unistd.h`, `stdlib.h`, `locale.h`.
- Optional AST/Sfio stack support when `_PACKAGE_ast` and `REG_DISCIPLINE` are enabled.
- Regex implementation feature macros such as `REG_EXTENDED`, `REG_SHELL`, `REG_DISCIPLINE`, `REG_VERSIONID`, and many others control what tests can run and how specs are interpreted.

## Integration Points
- Consumes external regex testdata files in its own five-field tab-delimited format.
- Acts as a portability harness for whichever regex library is provided by the current build environment.
- Optional locale control lines integrate with libc locale behavior through `setlocale`.
- Optional discipline callbacks integrate with regex engines exposing `regdisc_t`.

## Risks
- The file encodes a large feature matrix with many `#ifdef` branches, so behavior varies significantly by platform and regex library.
- Signal-catching and long-jump style recovery reduce crash impact but make reasoning about cleanup and control flow harder.
- The parser is permissive and format-dense; malformed lines can produce hard-to-debug harness behavior.
- Expected behavior includes unspecified and implementation-defined regex semantics, so false positives/negatives depend on feature macros and ignore flags.

## Test/Build Signals
- The file is explicitly documented as a standalone harness buildable with `cc -o testregex testregex.c`.
- `--man`/`-h` help text exposes the supported execution and reporting modes, which is a strong signal that this source is intended for manual and automated conformance runs.
- Summary counters (`tests`, `errors`, `warnings`, `ignored`, `unspecified`, `signals`) show that pass/fail accounting is part of the harness contract.
