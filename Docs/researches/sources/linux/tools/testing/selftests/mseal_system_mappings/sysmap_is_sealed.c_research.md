# Research: sources/linux/tools/testing/selftests/mseal_system_mappings/sysmap_is_sealed.c

## Purpose
This kselftest verifies that selected kernel-created system mappings are reported as sealed in `/proc/self/smaps` when `KCONFIG_MSEAL_SYSTEM_MAPPINGS=y`. It treats special mappings such as `[vdso]`, `[vvar]`, `[sigpage]`, `[vectors]`, and `[uprobes]` as expected-sealed mappings, while `[stack]` is the negative control expected to remain unsealed.

## Important APIs/Data Structures
The file uses the kselftest harness fixture and variant APIs: `FIXTURE(basic)`, `FIXTURE_VARIANT(basic)`, `FIXTURE_VARIANT_ADD()`, and `TEST_F()`. The fixture owns one `FILE *maps` opened on `/proc/self/smaps`. Each variant provides a mapping name and expected boolean sealed state. Local parsing constants are `VMFLAGS`, `MSEAL_FLAGS` (`"sl"`), and `MAX_LINE_LEN`.

## Control Flow
Fixture setup opens `/proc/self/smaps`, skipping the current test if the proc file cannot be opened. `has_mapping()` scans from the current file position looking for a mapping name. `mapping_is_sealed()` then continues scanning until the next `VmFlags:` line and checks for the `sl` flag. The single test body skips variants whose mapping is absent on the running architecture and otherwise compares the expected sealed state against the parsed flag.

## Dependencies
The test depends on procfs `smaps`, the kernel's `VmFlags` formatting, the kselftest harness headers, and architecture/kernel support for the named special mappings. It does not use the namespace test utilities.

## Integration Points
It integrates with the `mseal_system_mappings` selftest suite and is intended to detect regressions in kernel mmap sealing policy for system mappings. The variant list is the main extension point for adding new architecture-specific mappings or changing expectations.

## Risks
The parser is stateful because both helper functions consume the same `FILE *`; after `has_mapping()` finds a mapping, `mapping_is_sealed()` assumes the stream is positioned before that mapping's `VmFlags:` line. Variant ordering and missing mappings can affect subsequent stream position. The string check for `"sl"` is simple and depends on the exact flag token being present in `VmFlags`.

## Test/Build Signals
A passing run reports the expected sealed state for each present mapping. Missing optional mappings produce skips, not failures. Build coverage comes from compiling this file with the kselftest harness in the mseal system mappings selftest target.
