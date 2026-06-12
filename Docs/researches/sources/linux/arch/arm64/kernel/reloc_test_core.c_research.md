# Research: sources/linux/arch/arm64/kernel/reloc_test_core.c

## Purpose
- Provides a loadable relocation self-test module that exercises multiple AArch64 relocation forms and reports pass/fail results at init time.
- Supplies absolute-symbol constants and expected values matched by the assembly helpers in `reloc_test_syms.S`.

## Important APIs/Data Structures
- Absolute-symbol setup macros `SET_ABS(...)` defining `sym64_abs`, `sym32_abs`, and `sym16_abs`.
- `funcs[]`: table pairing relocation names, test functions, and expected results.
- `reloc_test_init()`: iterates the table, invokes each assembly helper, and logs the outcome.

## Control Flow
- Module init prints a header, then runs each relocation probe function from `funcs[]`.
- Each return value is compared to the expected constant or symbol address; pass/fail is logged per row, with an extra error line on mismatch.
- Module exit is empty; the module exists only as a runtime validation shim.

## Dependencies
- Depends on the assembly routines in `reloc_test_syms.S` and on symbols like `memstart_addr`.
- Uses standard module init/exit infrastructure and kernel logging.

## Integration Points
- Acts as a focused validation aid for relocation handling elsewhere in arm64, especially code paths like `relocate.c`.
- Demonstrates both absolute and relative relocation expectations in executable code.

## Risks
- This is a diagnostic module, not production boot logic, but stale expectations would hide relocation regressions or produce false alarms.
- Uses architecture/linker details directly, so toolchain changes can invalidate tests.

## Test/Build Signals
- The module itself is the test signal: boot/module logs show one line per relocation type with `pass` or `fail`.
- Presence of explicit expected values makes regressions easy to detect when the module is run.

