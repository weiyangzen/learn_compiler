# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_control_rw.c

## Purpose
This file is a large KUnit suite for Cirrus `cs_dsp` coefficient-control read/write semantics. It validates how firmware-defined controls are exposed through `struct cs_dsp_coeff_ctl` across DSP families (`WMFW_ADSP2` 16-bit, `WMFW_ADSP2` 32-bit, and `WMFW_HALO`) and firmware versions. The tests focus on runtime register-backed access, cached access after stop, offset/length slicing, bounds checks, flag-driven permissions, and behavior when the currently loaded/running firmware no longer matches a control.

## Important APIs and Data Structures
- `struct cs_dsp_test_local`: per-test local state with a mock XM header, wmfw builder, and target wmfw version.
- `struct cs_dsp_ctl_rw_test_param`: parameter payload for KUnit matrix cases, carrying memory type, algorithm ID, DSP-word offset, byte length, control type, and flags.
- `cs_dsp_ctl_rw_test_algs[]`: fixed mock algorithm catalog that gives each algorithm distinct XM/YM/ZM base ranges so the tests can compute expected register addresses deterministically.
- `mock_coeff_template`: baseline control descriptor reused and specialized per case before being injected into a mock algorithm-info block.
- Helper APIs from `cs_dsp_test_utils`: `cs_dsp_mock_wmfw_init`, `cs_dsp_mock_wmfw_add_data_block`, `cs_dsp_mock_wmfw_start_alg_info_block`, `cs_dsp_mock_wmfw_add_coeff_desc`, `cs_dsp_mock_wmfw_get_firmware`, `cs_dsp_mock_regmap_init`, `cs_dsp_mock_base_addr_for_mem`, `cs_dsp_mock_regmap_drop_bytes`, `cs_dsp_mock_regmap_is_dirty`, and XM-header helpers.
- Core DSP APIs under test: `cs_dsp_power_up`, `cs_dsp_run`, `cs_dsp_stop`, `cs_dsp_remove`, `cs_dsp_coeff_lock_and_read_ctrl`, and `cs_dsp_coeff_lock_and_write_ctrl`.
- KUnit cleanup wrappers created with `KUNIT_DEFINE_ACTION_WRAPPER` ensure `put_device`, `cs_dsp_stop`, and `cs_dsp_remove` run automatically.

## Control Flow
`cs_dsp_ctl_rw_test_common_init()` builds the test fixture. It allocates `struct cs_dsp_test`, creates a KUnit device, attaches a mock regmap, synthesizes an XM header containing several algorithms, creates a wmfw builder preloaded with that header, allocates `dsp->client_ops`, initializes the DSP backend with `cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`, and registers teardown.

Each test then follows a common pattern:
1. Resolve the algorithm entry and base address with `_find_alg_entry()` and `_get_alg_mem_base_words()`.
2. Seed mock register space with deterministic or random bytes.
3. Build an algorithm-info block containing one coefficient descriptor that points at the chosen memory region, offset, length, and flags.
4. Materialize a firmware blob and call `cs_dsp_power_up()`, then fetch the first created control from `dsp->ctl_list`.
5. Optionally start the DSP with `cs_dsp_run()` so reads/writes hit live registers instead of cached copies.
6. Exercise one read/write path and compare return codes and byte-for-byte contents against either registers or cached control state.

The test bodies are grouped by behavior:
- `cs_dsp_ctl_write_running()` and `cs_dsp_ctl_read_volatile_running()` verify live register access while firmware runs.
- `cs_dsp_ctl_read_volatile_*` and `cs_dsp_ctl_write_volatile_*` validate how volatile controls behave before start, after stop, after power-down, and after a different firmware image is loaded or run.
- `cs_dsp_ctl_read_with_seek`, `cs_dsp_ctl_read_cache_with_seek`, `cs_dsp_ctl_write_with_seek`, and `cs_dsp_ctl_write_cache_with_seek` verify partial access beginning at non-zero DSP-word offsets.
- `*_truncated` variants verify short-length reads/writes that do not cover the whole control.
- `*_oob` and `*_length_overflow` cases assert failure on invalid seek/length combinations.
- `cs_dsp_ctl_read_from_writeonly()` and `cs_dsp_ctl_write_to_readonly()` validate permission enforcement.

The bottom of the file builds large parameter matrices with `KUNIT_ARRAY_PARAM()` for varying lengths, offsets, memory types, algorithm IDs, and flag combinations. Separate `kunit_suite` registrations bind those matrices to HALO and ADSP2 fixtures.

## Dependencies
- KUnit infrastructure from `<kunit/...>`.
- Cirrus DSP public API from `<linux/firmware/cirrus/cs_dsp.h>` and firmware format constants from `<linux/firmware/cirrus/wmfw.h>`.
- Test-only helpers from `<linux/firmware/cirrus/cs_dsp_test_utils.h>`.
- Regmap, random byte generation, Linux lists, and device lifetime helpers.
- Internal DSP initialization entry points `cs_dsp_adsp2_init()` and `cs_dsp_halo_init()` are selected based on `dsp->type`.

## Integration Points
- This file is not a standalone module; it is one KUnit suite contributor within the Cirrus firmware test area and is activated through `kunit_test_suites(...)`.
- It depends on the mock firmware builder and mock regmap model to simulate what production `cs_dsp_power_up()` and control helpers would do against real hardware mappings.
- `cs_dsp_tests.c` supplies the tiny module shell and namespace imports that make these KUnit suites linkable.
- The file validates both firmware parsing and control IO behavior, so regressions here usually indicate changes in `cs_dsp` control creation, cache policy, permission handling, or address calculations.

## Risks
- The suite is heavily coupled to mock register geometry helpers and hard-coded algorithm memory bases; if the mock model diverges from production memory layout rules, the tests can pass while real hardware behavior differs.
- Only the first entry in `dsp->ctl_list` is used in each case, so these tests do not explore multi-control ordering bugs.
- Many assertions rely on cache cleanliness after dropping expected writes; unexpected benign cache artifacts could cause failures that are hard to attribute.
- `flags == 0` is treated in several matrices as effectively volatile while firmware runs, so semantic changes in control-flag defaults could invalidate many cases at once.
- The tests cover permission and bounds handling thoroughly, but they do not verify concurrency or locking interactions beyond the single-threaded `cs_dsp_coeff_lock_*` API contract.

## Test/Build Signals
- Strong KUnit signal: five slow suites are registered, covering HALO plus ADSP2 16-bit/32-bit with wmfw v1/v2.
- The file compiles only in a kernel test environment with Cirrus test utilities and exported KUnit hooks available.
- Successful cases usually conclude by dropping expected register-cache writes and asserting `cs_dsp_mock_regmap_is_dirty(priv, true)` is false, which acts as a secondary signal that no stray register writes occurred.
- Failure signatures are likely to appear as KUnit expectation mismatches on return codes, byte comparisons, or unexpected dirty regmap state.
