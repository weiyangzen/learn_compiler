# Research: sources/linux/arch/s390/lib/test_kprobes.c

## Purpose
This file defines a KUnit test suite that verifies s390 kprobe registration rejects offsets that point into invalid or unsupported instruction positions.

## Important APIs/Data Structures
The suite uses one static `struct kprobe kp`, helper setup functions `setup_kprobe()` and `test_kprobe_offset()`, and four test cases targeting odd-byte offsets and offsets into 4-byte or 6-byte instructions.

## Control Flow
Each test registers a probe at offset 0 to confirm the symbol itself is probeable, unregisters it if successful, then tries the problematic offset and expects `-EINVAL`. The suite is registered with `kunit_test_suites()`.

## Dependencies
It depends on KUnit, the kprobes core, and offset symbols declared in `test_kprobes.h` and defined by the assembly fixture file.

## Integration Points
This file tests assumptions baked into the kprobe helper logic from `probes.c`. The local Makefile includes it in the composed `test_kprobes_s390` object when `CONFIG_S390_KPROBES_SANITY_TEST` is enabled.

## Risks
The tests are narrowly scoped; they validate rejection of specific offsets but do not exhaustively cover all prohibited opcodes or fixup types. If the architecture probe decoder changes, these tests may need parallel updates to remain meaningful.

## Test/Build Signals
This file is itself a test/build signal. Successful KUnit execution under the relevant config confirms expected `register_kprobe()` behavior for the covered edge cases.
