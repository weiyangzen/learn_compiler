# Research: sources/linux/drivers/dma-buf/selftest.h

## Purpose
Declares the shared selftest harness interface used by the DMA-BUF selftest translation units.

## Important APIs/data structures
- Generated test prototypes from `selftests.h` via `#define selftest(name, func) int func(void);`
- `struct subtest { int (*func)(void *data); const char *name; }`
- `__subtests()` declaration
- Convenience macros:
  - `subtests(T, data)`
  - `SUBTEST(x)`

## Control flow
There is no runtime logic in the header. Macro expansion generates prototypes for all top-level selftests and offers a uniform wrapper for per-file subtest tables.

## Dependencies
- `selftests.h`
- Basic compiler helpers from `<linux/compiler.h>`

## Integration points
- Included by `selftest.c` and all `st-*` selftest implementation files.
- Encodes the per-subtest ABI expected by the harness.

## Risks
- Because the top-level prototypes are generated from `selftests.h`, list and implementation drift would fail at compile time rather than runtime.

## Test/build signals
- Build signal: compile errors will surface immediately if a selftest listed in `selftests.h` is missing.
- Functional signal: `SUBTEST(x)` standardizes name/function pairing for subtest logs and filtering.
