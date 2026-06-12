# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/autoload.c

## Purpose

`autoload.c` tests libbpf program autoload control. It verifies that a known broken program causes full open-and-load failure, and that disabling that program's autoload allows the remaining skeleton to load and attach.

## Important APIs and Data Structures

The file uses `test_autoload.skel.h`, generated skeleton open/load/attach/destroy functions, and `bpf_program__set_autoload()`. BSS flags `prog1_called`, `prog2_called`, and `prog3_called` report observed execution.

## Control flow

`test_autoload()` first expects `test_autoload__open_and_load()` to fail because `prog3` is broken. It then opens the skeleton without loading, disables autoload for `prog3`, loads and attaches the skeleton, sleeps, and checks that the loadable programs were called while `prog3` was not.

## Dependencies

The test depends on libbpf skeleton autoload semantics, `test_progs.h`, and the generated BPF object containing one intentionally broken program.

## Integration points

It verifies a core skeleton workflow: users can prevent selected programs from loading by changing autoload before `__load()`. This matters for feature-gated or optional BPF programs.

## Risks

The test intentionally relies on a broken BPF program; if that program stops being invalid, the first assertion fails. The checks use legacy `CHECK` semantics where the condition describes failure, so maintaining the polarity is important.

## Test and Build Signals

Success is initial open-and-load failure, subsequent open/load/attach success after disabling `prog3`, and BSS state showing only the intended programs were called.
