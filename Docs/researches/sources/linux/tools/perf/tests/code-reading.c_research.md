# Research: sources/linux/tools/perf/tests/code-reading.c

## Purpose
This test validates that perf can read object code bytes for sampled IPs and that those bytes match bytes read by objdump.

## Important APIs and Data Structures
`tested_section` and an rb-tree avoid retesting the same DSO/address. Objdump parsing helpers read hex bytes from disassembly output. `read_object_code` resolves IPs to maps/DSOs, reads bytes with `dso__data_read_offset`, reads matching bytes via objdump, and compares buffers.

## Control flow
`do_test_code_reading` builds a live machine, loads kernel maps, creates thread and CPU maps, tries events from kernel-capable to user-only alternatives, records a workload, then processes mmap events. Sample events are parsed and passed to `read_object_code`; non-sample events update the machine. `test__code_reading` tries normal mode and then kcore mode, treating several environmental limitations as non-fatal success.

## Dependencies
It depends on perf evlist/evsel/mmap machinery, machine/map/symbol/DSO APIs, objdump, proc/kernel map availability, temporary workload activity, and `test_objdump_path` from `builtin-test.c`.

## Integration points
Registered as `DEFINE_SUITE("Object code reading", code_reading)`. It uses perf's recording internals and symbol subsystem rather than an external perf command.

## Risks
Objdump parsing is architecture-sensitive, with special RISC-V stop-address handling. Kernel maps may be inaccurate, so kernel comparisons can reduce length or skip. Kcore, vmlinux, permissions, compressed modules, and event availability all influence coverage.

## Test and Build Signals
Runtime signal is `perf test "Object code reading"` returning success, including acceptable no-vmlinux, no-kcore, no-access, or no-kernel-object outcomes.
