# Research: sources/linux/lib/tests/longest_symbol_kunit.c

## Purpose
This KUnit file verifies that a symbol whose generated name reaches `KSYM_NAME_LEN` can be emitted, called directly, and found through kallsyms lookup.

## Important APIs/Data Structures
- Macro chain `DI` through `DDDDDI` expands `LONGEST_SYM_NAME` into a 511-character symbol name.
- `RETURN_LONGEST_SYM` is the expected function return sentinel.
- `_Static_assert(sizeof(__stringify(LONGEST_SYM_NAME)) == KSYM_NAME_LEN, ...)` enforces the compile-time symbol length contract.
- `struct kprobe` is used to discover `kallsyms_lookup_name`.

## Control Flow
The generated `LONGEST_SYM_NAME()` function returns the sentinel. `test_longest_symbol()` calls it directly. `test_longest_symbol_kallsyms()` registers a kprobe on `kallsyms_lookup_name`, captures its address, unregisters the probe, resolves the long symbol by string name, and calls the resolved function pointer.

## Dependencies
The file depends on KUnit, stringify helpers, kprobes, and kallsyms. The source comment gives a run command requiring x86_64 plus `CONFIG_KPROBES=y`, `CONFIG_MODULES=y`, and disabled CPU mitigations/GCOV for the stated scenario.

## Integration Points
The suite is registered as `longest-symbol`. It exercises the symbol table, generated symbol-name length limits, and kprobe-based access to kallsyms lookup.

## Risks
The kallsyms test depends on kprobe registration succeeding for `kallsyms_lookup_name`; if kprobes are unavailable or policy changes block the symbol, the test fails. The symbol-length assertion is compile-time brittle by design and will flag changes to `KSYM_NAME_LEN` or macro expansion behavior.

## Test/Build Signals
The source registers two KUnit cases. A healthy build proves the longest generated name matches `KSYM_NAME_LEN`; a healthy run proves direct execution and kallsyms lookup both return `RETURN_LONGEST_SYM`.
