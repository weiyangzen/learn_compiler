# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/read_vsyscall.c

## Purpose
This x86_64-only test verifies BPF helper return codes when attempting to read from the legacy vsyscall address using kernel, user, and copy-from-user helper variants.

## Important APIs/data structures
- `VSYSCALL_ADDR` comes from `<asm/vsyscall.h>` on x86_64 and is zero on other architectures to allow build.
- `struct read_ret_desc all_read[]` lists helper names and expected return codes.
- Uses `read_vsyscall.skel.h` and BSS arrays `read_ret`, `target_pid`, and `user_ptr`.

## Control flow
Non-x86_64 builds skip at runtime. On x86_64, the test loads/attaches the skeleton, sets the current PID and `user_ptr` to `VSYSCALL_ADDR`, triggers the program with `usleep(1)`, and verifies each recorded helper return code matches the expected `-ERANGE` or `-EFAULT`.

## Dependencies
Requires x86_64 for meaningful vsyscall address testing, generated skeleton, and BPF helper support for the read variants.

## Integration points
The BPF program records helper return values in BSS; user space supplies the target address and compares against the table.

## Risks
Runtime systems may disable the actual vsyscall page, but the test comments state that should not change expected error codes. Non-x86 architectures intentionally skip.

## Test/build signals
Pass on x86_64 requires load/attach success and every `read_ret[i]` equal to the table value; non-x86 pass path is skip.
