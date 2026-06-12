# Research: sources/linux/tools/perf/util/clockid.h

## Purpose
Declares clockid parsing and reverse-name lookup helpers for perf recording options.

## Important APIs/data structures
Declares `parse_clockid(const struct option *opt, const char *str, int unset)` and `clockid_name(clockid_t clk_id)`.

## Control flow
No runtime logic lives in the header. It forward declares `struct option` and includes `<time.h>` for `clockid_t`.

## Dependencies
Only depends on standard time definitions and parse-option type compatibility.

## Integration points
Included by option tables and reporting/debug code that needs to parse or display clock ids.

## Risks
Callers of `parse_clockid` must store a `struct record_opts *` in `option.value`, as assumed by the implementation.

## Test/build signals
Compilation catches signature mismatches with parse-options users. Runtime behavior is covered through `clockid.c` tests.
