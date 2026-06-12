# Research: sources/linux/scripts/Makefile.vmlinux_o

## Purpose
`Makefile.vmlinux_o` links all built-in archives and libraries into the relocatable `vmlinux.o` used for modpost, objtool, and final vmlinux linking.

## Important APIs/data structures
It defines `.tmp_initcalls.lds`, `initcalls-lds`, `objtool-enabled`, vmlinux objtool args, `vmlinux-o-ld-args-*`, `cmd_ld_vmlinux.o`, and `rule_ld_vmlinux.o`.

## Control flow
The file optionally generates an initcall ordering linker script for Clang LTO, configures objtool to run on `vmlinux.o` for delayed objtool or noinstr validation, links `vmlinux.a` and `KBUILD_VMLINUX_LIBS` with whole-archive/start-group semantics, emits optional map files, records objtool dependencies, and runs function-name checks.

## Dependencies
It depends on `vmlinux.a`, kernel libraries, linker, optional generated initcall ordering script, objtool configuration from `Makefile.lib`, and `check-function-names.sh`.

## Integration points
`vmlinux.o` feeds modpost, final vmlinux linking, and built-in module range generation.

## Risks
Link ordering and initcall ordering are critical. LTO and objtool delayed validation change where errors are reported and can expose whole-program issues.

## Test/build signals
Builds should emit `LD vmlinux.o`, produce optional `.tmp_initcalls.lds`, run objtool/check-function-names as configured, and save `.vmlinux.o.cmd`.
