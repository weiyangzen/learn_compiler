# Research: sources/linux/tools/perf/tests/hists_common.h

## Purpose
This header declares the shared fake address space used by perf histogram tests. It centralizes fake PIDs, mapping bases, symbol offsets, full fake IPs, and helper prototypes.

## Important APIs/data structures
The header forward-declares `struct machine` and `struct machines`, then defines constants such as `FAKE_PID_PERF1`, `FAKE_MAP_LIBC`, `FAKE_SYM_OFFSET1`, and composed IP macros like `FAKE_IP_PERF_MAIN`. It declares `setup_fake_machine()`, `print_hists_in()`, and `print_hists_out()`.

## Control flow
There is no executable control flow in this header. The embedded table comment documents the fake environment that `setup_fake_machine()` must create: three processes, three mappings per process, and three symbols per mapping.

## Dependencies
The declarations are intentionally light, using forward declarations so consumers do not need the full machine headers at include time. Concrete dependencies are supplied by `hists_common.c` and by each hists test file.

## Integration points
The constants are used directly in fake sample arrays across hists tests. Because expected outputs are written against these values, this header acts as a contract between the fixture and tests for filtering, sorting, linking, and callchain cumulation.

## Risks
Changing any address or PID macro can silently invalidate expected histogram ordering and collapse behavior. The composed IP macros omit parentheses, so callers should avoid embedding them in expressions where precedence matters.

## Test/build signals
The header has no standalone test suite. Build failures would appear in consumers if declarations or macros drift from `hists_common.c`; runtime failures appear as unresolved sample locations or unexpected hists output in dependent suites.
