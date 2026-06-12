# Research: sources/linux/arch/s390/boot/pgm_check.c

## Purpose
This file is the decompressor program-check and stack-trace diagnostics path. It either fixes up faults that are covered by the exception table or emits a full early-boot crash report and converts the PSW into disabled wait state.

## Important APIs/Data Structures
Its exported functions are print_stacktrace and do_pgm_check. Important internal pieces are the boot_stack definition that bounds stack walking, the __start___ex_table/__stop___ex_table range, extable_insn for matching faulting instructions, and ex_handler for fixup-based recovery.

## Control Flow
do_pgm_check first tries ex_handler; if a matching EX_TYPE_FIXUP entry exists, it rewrites regs->psw.addr to the fixup target and returns. Otherwise it optionally dumps the boot ring buffer, prints kernel version, command line, fault code, KASLR offsets, PSW, GPRs, a walked backchain stack trace, and the last breaking-event address, then forces the PSW wait bit and clears I/O and external enables.

## Dependencies
It depends on lowcore and pt_regs layout, the boot ring buffer and printk path, stack-frame conventions, exception table entries generated elsewhere, and boot globals such as early_command_line and kernel_version.

## Integration Points
The assembly startup path exposes a local program-check handler entry that ultimately lands in this logic. boot_panic also uses print_stacktrace directly, so the symbolic stack formatting in printk.c is part of the same diagnostic flow.

## Risks
Early fault handling is fragile because it runs in already-broken conditions. Incorrect exception-table interpretation could continue execution unsafely, while incorrect stack walking or symbolization could mislead debugging without changing the failure itself.

## Test/Build Signals
There are no direct tests, but fixup-capable instructions with EX_TYPE_FIXUP entries are expected to recover cleanly, and unrecoverable faults should produce detailed boot-console output instead of hanging silently. Build signals include successful resolution of exception table symbols and pt_regs layout assumptions.
