# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/probe_read_user_str.c

## Purpose
This test validates `bpf_probe_read_user_str`-style user string copying through a skeleton that reads a userspace pointer for the current PID.

## Important APIs/data structures
- `str1`, `str2`, and `str3` provide strings of different lengths.
- `test_one_str()` prepares a 256-byte user buffer, sets `skel->bss->user_ptr`, triggers the tracepoint, and verifies copied bytes and trailing zeroing.
- `test_probe_read_user_str()` loads/attaches `test_probe_read_user_str` and sets `skel->bss->pid`.

## Control flow
The entry point loads the skeleton, sets the target PID, attaches it, and calls `test_one_str()` for each test string. The helper fills the source buffer with ones after the string, triggers the program with `usleep(1)`, asserts the BPF helper did not return a negative value, compares the copied string, and verifies no bytes beyond the string remain from the source padding.

## Dependencies
Requires generated skeleton, a tracepoint attach in the BPF program, and helper behavior that records `ret` and `buf` in BSS.

## Integration points
The BPF-side program filters by PID and reads `user_ptr` from BSS. The user-space harness supplies the pointer and validates the BPF-owned output buffer.

## Risks
The trigger is timing-based (`usleep(1)`) and assumes the attached program runs during that sleep path. The trailing-byte check depends on BPF-side buffer clearing semantics.

## Test/build signals
Pass requires skeleton open/load/attach, nonnegative BPF helper return, exact string copy for all three strings, and zeroed trailing output bytes.
