# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/varlen.c

## Purpose
Validates variable-length data capture from a BPF program by feeding two strings, toggling capture, and checking payload lengths, totals, concatenated bytes, and a bad-read result.

## Important APIs/Data Structures
Uses `test_varlen` skeleton, its `bss` and `data` sections, fixed string inputs, `CHECK_VAL`, `memcpy`, `memcmp`, `usleep`, and `getpid`.

## Control Flow
`test_varlen()` opens and loads the skeleton, attaches it, writes the current PID and input buffers into BSS, toggles `capture`, sleeps briefly to allow execution, then verifies four captured payload variants and the expected `-EFAULT` bad-read side effect.

## Dependencies
Depends on `test_progs.h`, `time.h`, and `test_varlen.skel.h`. The actual tracing and buffer-fill behavior lives in the paired BPF object behind the skeleton.

## Integration Points
Integrates user-space selftest assertions with BPF global `.bss` and `.data` variables and the skeleton attach lifecycle.

## Risks
The sleep-based trigger window is timing sensitive. Failures can also come from mismatched expected string layout, missing attachment points, or BPF-side changes to which storage section receives each payload.

## Test/Build Signals
Success is indicated by skeleton load/attach, payload lengths equaling the C string sizes, concatenated content matching `"Hello, \0World!\0"`, and `ret_bad_read` reporting `-EFAULT`.
