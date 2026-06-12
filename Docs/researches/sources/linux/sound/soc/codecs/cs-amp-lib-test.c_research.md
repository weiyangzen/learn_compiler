# Research: sources/linux/sound/soc/codecs/cs-amp-lib-test.c

## Purpose

`cs-amp-lib-test.c` is the KUnit suite for the Cirrus smart-amplifier library in `cs-amp-lib.c`. It validates EFI calibration parsing and writing, DSP calibration coefficient reads/writes, ambient-temperature writes, vendor speaker ID handling, and Dell SSIDExV2 variant parsing. It uses KUnit static stubs to replace the library's EFI and DSP accessors with deterministic in-test behavior.

## Important APIs and Data Structures

The suite state is `struct cs_amp_lib_test_priv`, which stores a faux amplifier device, a mutable calibration EFI blob, a list of captured firmware-control writes, and the most recent EFI attributes. `struct cs_amp_lib_test_ctl_write_entry` records a coefficient control name and value. `struct cs_amp_lib_test_param` drives parameterized tests for amp counts, amp indexes, and SSIDExV2 strings.

The tests depend on `cs_amp_test_hooks`, which exposes internal library functions when `CONFIG_SND_SOC_CS_AMP_LIB_TEST_HOOKS` is enabled. The suite stubs `get_efi_variable`, `set_efi_variable`, `write_cal_coeff`, and `read_cal_coeff`. Common helpers include `cs_amp_lib_test_init_dummy_cal_blob()` for constructing valid random calibration arrays and `cs_amp_lib_test_get_target_uid()` for deriving the target UID of the current parameterized entry.

## Control Flow

Each test case runs `cs_amp_lib_test_case_init()`, allocates private state, initializes the write list, creates a `faux_device`, and registers cleanup with `kunit_add_action_or_reset()`. Test cases then activate static stubs for the specific EFI or DSP behavior under examination and call the exported `cs_amp_*` APIs.

EFI read tests simulate truncated headers, bad counts, absent variables, HP-specific calibration variables, UID lookup, index lookup, checked fallback, out-of-range indexes, zero UID behavior, and entries marked empty by zero timestamps. Parameterized cases cover amp counts from two through eight and every valid amp index for those counts.

DSP coefficient tests stub write and read callbacks. The write test verifies four writes occur and that the checksum control is written last with `calR + 1`. The read test verifies ambient, resistance, status, and a non-zero timestamp. The ambient test verifies `cs_amp_write_ambient_temp()` writes only the ambient control.

EFI write tests cover creating new variables, writing explicit indexes, unspecified maximum amp count, zero-filled BIOS-reserved storage, growing existing variables, appending by UID or index, replacing by UID or index, deduplicating duplicate targets, finding free slots, rejecting zero target IDs, preserving original data on write denial, preserving EFI attributes, and updating HP-specific calibration storage when that variable exists.

Vendor tests cover Lenovo and HP speaker ID byte variables, illegal values, oversized EFI reads, missing variables, valid Dell SSIDExV2 strings, invalid SSIDExV2 strings, non-Dell rejection, and not-found behavior. The suite registers all cases under KUnit suite name `snd-soc-cs-amp-lib-test`.

## Dependencies

The file depends on KUnit, KUnit resources, KUnit static stubs, faux devices, random data generation, list helpers, EFI GUID definitions, Cirrus DSP headers, `<sound/cs-amp-lib.h>`, and PCI vendor IDs. It imports namespace `SND_SOC_CS_AMP_LIB`. The suite is meaningful only when the library exposes `cs_amp_test_hooks`.

## Integration Points

This is not a runtime codec driver; it integrates with the kernel test framework. It directly exercises the public functions exported by `cs-amp-lib.c` while redirecting the library's hardware/firmware boundaries. Its faux device supplies a realistic `struct device` for devm allocation and logging paths. Parameter arrays feed `KUNIT_CASE_PARAM()` generators for calibration lookup and SSIDExV2 parsing.

## Risks

Because the tests use static stubs, they validate library control flow and data handling rather than real EFI runtime services or DSP firmware transactions. Random calibration data is adjusted to ensure valid timestamps and non-zero unique targets, but random content can still make assertions hard to debug if a failure depends on a specific generated value. The test doubles duplicate EFI variable names and GUIDs from the library, so changes in production constants require synchronized updates in the test file.

The suite assumes `cs_amp_test_hooks` is non-null; if test hooks are not enabled, initialization asserts. The test stubs sometimes return negative EFI values directly for wrong variables, matching existing test expectations but not real firmware behavior. Oversize and malformed SSIDExV2 cases focus on parser acceptance rather than all possible vendor string variants.

## Test and Build Signals

Build signals are successful compilation of the KUnit module and availability of `cs_amp_test_hooks`. Runtime success is the KUnit suite `snd-soc-cs-amp-lib-test` passing all cases, including parameterized calibration lookup for all listed amp counts/indexes and SSIDExV2 valid/invalid cases. Failures usually point to changed EFI layout rules, changed error mappings, changed calibration write ordering, broken deduplication/growth logic, or changed vendor ID parsing semantics.
