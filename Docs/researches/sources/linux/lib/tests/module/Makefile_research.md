# Research: sources/linux/lib/tests/module/Makefile

## Purpose
This Makefile builds generated kallsyms test modules for four Kconfig-controlled variants and wires their generated C sources into kbuild.

## Important APIs/Data Structures
- `obj-$(CONFIG_TEST_KALLSYMS_A)` through `obj-$(CONFIG_TEST_KALLSYMS_D)` select `test_kallsyms_[a-d].o`.
- `quiet_cmd_gen_test_kallsyms` and `cmd_gen_test_kallsyms` define the generator invocation.
- Pattern rule `$(obj)/%.c: $(src)/gen_test_kallsyms.sh FORCE` regenerates sources through kbuild `if_changed`.
- `targets += ...` declares generated C targets to kbuild bookkeeping.

## Control Flow
When a selected generated C file is needed, kbuild invokes `gen_test_kallsyms.sh` with the output path, `CONFIG_TEST_KALLSYMS_NUMSYMS`, and `CONFIG_TEST_KALLSYMS_SCALE_FACTOR`. The generated source is then compiled into the corresponding object if its `CONFIG_TEST_KALLSYMS_*` symbol is enabled.

## Dependencies
The Makefile depends on kbuild variables `obj`, `src`, `FORCE`, `if_changed`, and the config symbols controlling module selection and generator parameters.

## Integration Points
It integrates the shell generator with kernel module builds under `lib/tests/module`. The generated modules are designed to stress kallsyms symbol lookup and exported-symbol scale behavior.

## Risks
Generator changes or config values can alter generated source size substantially. The pattern rule applies to all matching generated C targets, so naming must remain consistent with `test_kallsyms_[a-d].c`. Missing or non-executable generator script would break all selected modules.

## Test/Build Signals
Successful kbuild output should show `GEN` for generated C files when needed and compile `test_kallsyms_[a-d].o` according to enabled configs. The `targets` declaration prevents stale generated-target handling issues.
