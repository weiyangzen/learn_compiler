# Research: sources/linux/lib/tests/module/gen_test_kallsyms.sh

## Purpose
This script generates C source files for kallsyms module tests. It emits modules with configurable exported symbol counts and simple runtime init behavior.

## Important APIs/Data Structures
- Inputs are output path `$1`, symbol count `$2`, and scale factor `$3`.
- `TEST_TYPE` is derived from target basename `test_kallsyms_[a-d].c`.
- `FIRST_B_LOOKUP` picks a symbol from module A for module B to reference.
- Generator functions emit a common module header, repeated exported integer symbols, per-test data, and module init/exit/license metadata.

## Control Flow
The script normalizes the output target under `lib/tests/module`, computes the test type, and adjusts `FIRST_B_LOOKUP` for symbol counts greater than two. A case statement generates type A with `NUM_SYMS` exported `a` symbols, type B with an extern reference to one A symbol, type C with `NUM_SYMS * SCALE_FACTOR` exported `c` symbols, and type D with double that scaled count.

## Dependencies
It depends on Bash, `basename`, `sed`, `seq`, shell arithmetic, and kbuild passing the target and config-derived numeric values. The generated C depends on module, init, printk, and `EXPORT_SYMBOL_GPL`.

## Integration Points
The paired Makefile invokes this script through `cmd_gen_test_kallsyms`. Generated modules integrate with kallsyms and module export infrastructure by producing many `auto_test_*` globals and exports.

## Risks
The script rewrites generated C files directly and assumes the target name format matches `test_kallsyms_[a-d].c`. Large config values can generate very large source files. Module B relies on module A's exported symbol being present for its extern reference scenario.

## Test/Build Signals
Build success is indicated by generated C files compiling into selected modules. Runtime module init returns `auto_runtime_test()`, which is zero for A/C/D and the selected A symbol value for B.
