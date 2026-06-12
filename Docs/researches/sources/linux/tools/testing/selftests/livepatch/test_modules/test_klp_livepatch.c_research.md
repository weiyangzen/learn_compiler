# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_livepatch.c

## Purpose
Basic livepatch module that replaces `cmdline_proc_show` and changes `/proc/cmdline` output.

## Important APIs/Data Structures
Defines `livepatch_cmdline_proc_show`, a `klp_func` mapping `cmdline_proc_show` to the replacement, vmlinux `klp_object`, and `klp_patch`.

## Control Flow
Module init enables the patch. The replacement prints the module name and a fixed live-patched message. Exit is empty.

## Dependencies
Depends on livepatch core, `seq_file`, and the `cmdline_proc_show` target symbol.

## Integration Points
Central module for livepatch, ftrace, kprobe, and sysfs scripts.

## Risks
Target symbol changes break the test. Exact output string is asserted by scripts.

## Test/Build Signals
Successful load makes `/proc/cmdline` read as `test_klp_livepatch: this has been live patched` and creates livepatch sysfs entries.
