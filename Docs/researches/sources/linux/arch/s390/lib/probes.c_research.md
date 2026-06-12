# Research: sources/linux/arch/s390/lib/probes.c

## Purpose
This file supplies common s390 instruction-analysis helpers for kprobes and uprobes, classifying unsupported opcodes, post-single-step fixup requirements, and certain long-relative instruction forms.

## Important APIs/Data Structures
It exports three helpers: `probe_is_prohibited_opcode()`, `probe_get_fixup_type()`, and `probe_is_insn_relative_long()`. The return values map directly onto kprobe/uprobe fixup policies such as `FIXUP_PSW_NORMAL`, `FIXUP_RETURN_REGISTER`, `FIXUP_BRANCH_NOT_TAKEN`, and `FIXUP_NOT_REQUIRED`.

## Control Flow
Each helper is a decode table over the intercepted instruction words. `probe_is_prohibited_opcode()` rejects instructions that cannot safely be probed. `probe_get_fixup_type()` selects how execution state should be repaired after single-stepping a probed instruction. `probe_is_insn_relative_long()` identifies long-relative instructions that need rewriting to avoid emulation.

## Dependencies
The file depends on s390 instruction decode helpers from `<asm/dis.h>` and kprobe-specific constants from `<asm/kprobes.h>`.

## Integration Points
It is used by both kprobes and uprobes, and the local Makefile includes it under either `CONFIG_KPROBES` or `CONFIG_UPROBES`. The kprobe sanity tests in this work item exercise assumptions made here.

## Risks
Decode tables are easy to let drift as the architecture evolves. Missing an unsupported instruction could produce unsafe probing, while over-restricting decode results would needlessly block valid instrumentation.

## Test/Build Signals
The presence of `test_kprobes.c` and `test_kprobes_asm.S` is a direct local signal that some boundary conditions are tested. Build coverage depends on kprobe/uprobe configs.
