# Research: sources/linux/sound/soc/codecs/wm_adsp_fw_find_test.c

## Purpose

`wm_adsp_fw_find_test.c` is a KUnit test suite for the firmware filename search logic in `wm_adsp.c`. It verifies search order, selected files, filename normalization, firmware-index naming coverage, and regression behavior against simulated firmware directory contents.

## Important APIs/Data Structures

- `struct wm_adsp_fw_find_test` stores a test DSP instance, returned firmware-file state, and an accumulated string of searched filenames.
- `struct wm_adsp_fw_find_test_params` describes each parameterized case: part, DSP name, firmware filename override, system name, ALSA prefix, optional/mandatory flags, expected files, expected search string, and optional dummy directory contents.
- `wm_adsp_fw_find_test_firmware_request_stub()` records exact search order and returns a dummy firmware when the requested filename matches the expected wmfw or bin.
- `wm_adsp_fw_find_test_firmware_request_simple_stub()` simulates lookup in a NULL-terminated directory listing for pick-file regression cases.
- `wm_adsp_fw_find_test_release_firmware_files_stub()` frees test-owned filenames without calling the real firmware release path.
- Parameter arrays cover full-search cases, system plus ALSA prefix cases, system-only cases, ALSA-prefix-only cases, no-qualifier cases, normalization cases, and directory-pick cases.

## Control Flow

- Each test allocates a private `struct wm_adsp`, a dummy component, and a KUnit device in `wm_adsp_fw_find_test_case_init()`.
- Search-order tests set DSP identity fields, activate static stubs for firmware request/release, call `wm_adsp_request_firmware_files()`, then compare the accumulated filename string against `expected_searches`.
- Pick-file tests build a display string of dummy directory contents, use the simple directory lookup stub, call the firmware request helper, and verify returned filenames and return code.
- The by-index test iterates over firmware indexes exposed by `wm_adsp_get_fwf_name_by_index()` and verifies each firmware stem appears in the search string.
- Exit cleanup calls the stub release helper to free any filenames retained in `found_fw`.

## Dependencies

- KUnit core, KUnit device helpers, and KUnit static stubs.
- KUnit-visible exports from `wm_adsp.c`: `wm_adsp_get_fwf_name_by_index()`, `wm_adsp_request_firmware_files()`, `wm_adsp_firmware_request()`, and `wm_adsp_release_firmware_files()`.
- `wm_adsp.h` for DSP and firmware-file structures.

## Integration Points

- The suite name is `wm-adsp-fw-find`.
- It imports `EXPORTED_FOR_KUNIT_TESTING` and uses static stubbing to intercept firmware requests inside `wm_adsp.c`.
- The tests encode the expected ABI for firmware naming under both legacy paths and `cirrus/` paths.

## Risks

- Expected search strings are exact, so intentional search-order changes require synchronized test updates.
- The test stubs return dummy static firmware objects; real firmware loader behavior such as permissions, filesystem timing, and release semantics is intentionally not covered.
- A TODO in the cases notes a possible limitation: ALSA-prefix-qualified files are not searched without a system name.
- `bin_mandatory` is represented in pick-file parameters, but the tested request helper only finds files; enforcement is completed later in `wm_adsp_power_up()`.

## Test/Build Signals

- Build signal is successful KUnit compilation with `CONFIG_KUNIT` and the KUnit static-stub infrastructure.
- Passing tests indicate stable firmware search order, expected filename normalization, correct optional WMFW behavior, and correct regression selection against the dummy directory listing.
- Failures usually identify a changed filename, changed fallback order, missing firmware stem, or unexpected file-retention behavior.
