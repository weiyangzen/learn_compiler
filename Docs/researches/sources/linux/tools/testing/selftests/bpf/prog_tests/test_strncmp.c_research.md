# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_strncmp.c

## Purpose
This test validates BPF `strncmp` helper semantics for accepted comparisons and verifier rejection of invalid helper argument forms.

## Important APIs/data structures
It uses `strncmp_test` skeleton programs selected via autoload. `trigger_strncmp()` sleeps briefly, reads `skel->bss->cmp_ret`, and normalizes it to -1/0/1. `strncmp_full_str_cmp()` mutates each byte of the BSS string to validate lexicographic less/greater behavior.

## Control flow
`test_test_strncmp()` runs four subtests. `strncmp_ret` loads and attaches only `do_strncmp`, sets `target_pid`, tests empty string, equal string, non-null-terminated string, and per-byte less/greater cases. The remaining three subtests enable invalid programs and assert load failure for non-constant size, writable target, and non-null-terminated target.

## Dependencies
Dependencies include `strncmp_test.skel.h`, skeleton rodata `target`, BSS `str`/`cmp_ret`, and verifier enforcement of helper constraints.

## Integration points
It integrates runtime helper behavior and verifier rejection cases in one host-side file using selective autoload.

## Risks
The success path depends on an attached program running after `usleep(1)`. Invalid-case assertions are tied to current verifier constraints and BPF program section layout.

## Test/build signals
Pass requires the valid program to load/attach and produce expected comparison signs, while all three invalid skeleton loads return errors.
