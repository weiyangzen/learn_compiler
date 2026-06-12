# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/linked_maps.c

## Purpose
Validates linked BPF object map resolution across compilation units. It confirms that the linked skeleton preserves map/data references and weak map resolution semantics when the attached program is triggered.

## Important APIs/data structures
Uses `linked_maps.skel.h`, `linked_maps__open_and_load()`, `linked_maps__attach()`, and BSS outputs `output_first1`, `output_second1`, and `output_weak1`. The trigger is a `SYS_getpgid` syscall.

## Control flow
`test_linked_maps()` opens and loads the skeleton, attaches all enabled programs, triggers the tracepoint/kprobe path with `syscall(SYS_getpgid)`, then checks the three BSS output values. Cleanup always destroys the skeleton.

## Dependencies
Depends on the generated linked-maps skeleton, syscall triggering, and the BPF selftest assertion framework from `test_progs.h`.

## Integration points
The file is a host-side check for libbpf linked-object behavior. It integrates through the normal selftest entry point `test_linked_maps()` and validates state exposed by the BPF program's `.bss` map.

## Risks
The test is small but tightly coupled to constants produced by the BPF-side linked objects. If the BPF object layout, weak symbol winner, or trigger attachment changes, the expected values must change with it.

## Test/build signals
A pass requires successful skeleton load/attach and BSS values `2000`, `2`, and `2` after the syscall trigger.
