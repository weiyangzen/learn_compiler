# Research: sources/gcc/libgcobol/posix/bin/scrape.awk

## Purpose
`scrape.awk` is a narrow text filter that extracts likely C declaration lines from section 2 man pages so `udf-gen` can parse them. It strips the manual down to the synopsis fragment and exits before prose or unsupported constructs confuse downstream parsing.

## Important APIs/data structures
- Pattern rules:
  - `/^UNIMPLEMENTED/`, `/^DESCRIPTION/`, and `/struct sched_param {$/` each terminate processing early.
  - `/SYNOPSIS/,/DESCRIPTION/` defines the extraction range.
  - Within that range, only lines ending in `..`, `,`, `{`, `}`, or `;` are printed.
- No persistent data structures; behavior is entirely line-oriented.

## Control flow
AWK scans input top to bottom. If an early-stop pattern is seen, it exits immediately. Otherwise, once inside the `SYNOPSIS` to `DESCRIPTION` range, it prints only lines matching the end-of-line punctuation heuristic. The result is a compact pseudo-header suitable for feeding into `pycparser`.

## Dependencies
- Requires an AWK implementation and manpage text already normalized by `col -b`.
- Assumes manual pages follow the expected section labels and synopsis formatting.

## Integration points
- Consumed directly by `sources/gcc/libgcobol/posix/bin/Makefile`.
- Feeds cleaned declarations into `sources/gcc/libgcobol/posix/bin/udf-gen`.
- Special-cases `struct sched_param` because that construct is unsupported or undesirable for the current binding generator path.

## Risks
- Heuristic extraction can drop valid declaration lines if the manpage format differs.
- Exiting at `DESCRIPTION` or `UNIMPLEMENTED` is brittle but intentional; reordered manuals may yield empty output.
- The `struct sched_param` hard stop means some interfaces are knowingly unhandled.

## Test/build signals
- The strongest signal is a non-empty `.scr` file that `udf-gen` can parse without `ParseError`.
- Failures usually surface downstream as empty scrape files or parse errors rather than AWK diagnostics.
- Regression testing should include representative man pages with pointers, arrays, and multi-line prototypes.
