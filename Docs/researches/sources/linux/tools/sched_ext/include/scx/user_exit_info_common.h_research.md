# Research: sources/linux/tools/sched_ext/include/scx/user_exit_info_common.h

## Purpose
This shared header defines the exit-info structure and size constants used by both BPF and userspace sched_ext components.

## Important APIs/Data Structures
`enum uei_sizes` defines `UEI_REASON_LEN`, `UEI_MSG_LEN`, and `UEI_DUMP_DFL_LEN`. `struct user_exit_info` contains `kind`, `exit_code`, fixed-size `reason`, and fixed-size `msg` fields.

## Control Flow
There is no runtime control flow. The structure is written by BPF and read by userspace.

## Dependencies
When `LSP` is defined, it includes `../vmlinux.h` to satisfy language-server or shared-type contexts. Otherwise it relies on types such as `s64` being available through the including environment.

## Integration Points
It is included by `user_exit_info.bpf.h` and `user_exit_info.h`, making it the ABI contract for scheduler exit reporting.

## Risks
Changing field order, sizes, or types would break BPF/userspace skeleton compatibility. Fixed buffers can truncate long kernel exit strings.

## Test/Build Signals
Successful BPF and userspace compilation validates type availability. Runtime UEI reporting validates that both sides agree on layout.
