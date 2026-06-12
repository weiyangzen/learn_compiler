# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_control_parse.c

## Purpose
This file is a KUnit test suite for parsing control descriptors from Cirrus WMFW algorithm-info blocks into `struct cs_dsp_coeff_ctl` objects. It verifies name handling differences between WMFW v1 and v2/v3, string-field padding/alignment, parsing of memory type/algorithm id/offset/length/type/flags, lookup behavior through `cs_dsp_get_ctl()`, uniqueness rules, and deduplication when firmware is reloaded.

## Important APIs and Data Structures
- `struct cs_dsp_test_local`: per-test fixture state holding the mock XM header, WMFW builder, and chosen WMFW version.
- `struct cs_dsp_ctl_parse_test_param`: parameter record carrying memory type, algorithm id, offset, length, control type, and flags for parser-focused cases.
- `cs_dsp_ctl_parse_test_algs[]`: mock algorithms used to populate the mandatory XM header and to provide algorithm ids for control ownership checks.
- `mock_coeff_template`: default coefficient descriptor; individual tests override selected fields before emitting it into mock firmware.
- `cs_dsp_ctl_alloc_test_string()`: helper for generating exact-length strings to stress parser handling of maximum-length names and descriptions.
- Core parsing/lookup APIs exercised indirectly or directly:
  - `cs_dsp_power_up()` to trigger WMFW parsing and control creation
  - `cs_dsp_get_ctl()` to validate lookup and identity matching
- Mock utilities used to assemble synthetic firmware:
  - `cs_dsp_mock_wmfw_init()`, `cs_dsp_mock_wmfw_add_data_block()`
  - `cs_dsp_mock_wmfw_start_alg_info_block()`, `cs_dsp_mock_wmfw_add_coeff_desc()`, `cs_dsp_mock_wmfw_end_alg_info_block()`, `cs_dsp_mock_wmfw_get_firmware()`
  - `cs_dsp_create_mock_xm_header()`
- Parsed control fields under inspection:
  - `ctl->subname`, `ctl->subname_len`
  - `ctl->alg_region.alg`, `ctl->alg_region.type`
  - `ctl->offset`, `ctl->type`, `ctl->flags`, `ctl->len`, `ctl->fw_name`

## Control Flow
- Fixture setup is centralized in `cs_dsp_ctl_parse_test_common_init()`.
  - It allocates the test-private wrapper, creates a dummy device, initializes the mock regmap, creates an XM header covering the synthetic algorithms, creates a WMFW builder, initializes `cs_dsp` for ADSP2 or HALO, and registers cleanup.
  - Wrapper init functions instantiate five environments: HALO WMFW v3, ADSP2 32-bit WMFW v1/v2, and ADSP2 16-bit WMFW v1/v2.
- Each test emits one or more synthetic coefficient descriptors into an algorithm-info block, converts the builder into `struct firmware`, and calls `cs_dsp_power_up()` to force the production parser to build controls.
- The suite is organized around parser concerns:
  - Name handling:
    - `cs_dsp_ctl_parse_v1_name()`, `_empty_v1_name()`, and `_max_v1_name()` prove WMFW v1 ignores descriptor names entirely.
    - `cs_dsp_ctl_parse_short_name()`, `_min_short_name()`, `_max_short_name()` prove v2/v3 use `shortname` as the control name.
    - `cs_dsp_ctl_parse_with_min_fullname()`, `_with_max_fullname()`, `_with_min_description()`, `_with_max_description()`, and `_with_max_fullname_and_description()` verify that variable-length `fullname` and `description` fields are skipped correctly and do not corrupt later fields.
  - Alignment:
    - `cs_dsp_ctl_shortname_alignment()`, `_fullname_alignment()`, and `_description_alignment()` emit strings of lengths 1 through 15 to ensure padded variable-length fields still allow correct parsing of later descriptor fields.
  - Lookup:
    - `cs_dsp_get_ctl_test()` validates name-based lookup across a mixed set of control names and offsets.
    - `cs_dsp_get_ctl_test_multiple_wmfw()` shows lookup resolves against the currently loaded firmware when the same control name exists in multiple firmware images.
    - `cs_dsp_ctl_v2_compare_len()` guards against prefix-matching bugs by ensuring name comparison uses full length, not shortest-prefix comparison.
  - Field parsing:
    - Parameterized tests validate memory type, algorithm id, `(alg id, mem type)` tuples, offset, length, control type, and flags.
    - `cs_dsp_ctl_illegal_type_flags()` expects `cs_dsp_power_up()` failure for invalid type/flag combinations, covering ACKED, HOSTEVENT, FWEVENT, and HOST_BUFFER constraints.
  - Identity/lifetime:
    - `cs_dsp_ctl_parse_fw_name()` verifies `fw_name` tagging across multiple firmware downloads.
    - `cs_dsp_ctl_alg_id_uniqueness()`, `_mem_uniqueness()`, and `_fw_uniqueness()` prove otherwise identical controls remain distinct across algorithm ids, memory regions, and firmware names.
    - `cs_dsp_ctl_squash_reloaded_controls()` and `cs_dsp_ctl_v2_squash_reloaded_controls()` verify a reloaded firmware does not duplicate already-created control objects in `dsp->ctl_list`.
- Parameter generators at the bottom define the exact input matrix:
  - memory type: XM, YM, ZM
  - algorithm ids: `0xb`, `0xfafa`, `0x9f1234`, `0xff00ff`
  - offsets from `0x0` through `0xffff`
  - lengths from `0x4` through `0xf000`
  - legal type/flag pairs and extensive illegal pair coverage
- Final `kunit_test_suites()` registration binds v1-only and v2/v3 case arrays to the five DSP/version variants.

## Dependencies
- KUnit: `<kunit/device.h>`, `<kunit/resource.h>`, `<kunit/test.h>`
- Cirrus DSP interfaces and mocks:
  - `<linux/firmware/cirrus/cs_dsp.h>`
  - `<linux/firmware/cirrus/cs_dsp_test_utils.h>`
  - `<linux/firmware/cirrus/wmfw.h>`
- Kernel primitives:
  - `<linux/list.h>` for list traversal
  - `<linux/mutex.h>` because `cs_dsp_get_ctl()` lookups are performed under `dsp->pwr_lock`
  - `<linux/regmap.h>` to seed readable data when non-volatile controls require cache initialization during parse
  - `<linux/build_bug.h>` indirectly through surrounding test utilities

## Integration Points
- This suite tests the parser through the same firmware-loading entry point used by runtime code, `cs_dsp_power_up()`, rather than by calling internal parsing helpers directly.
- It feeds the resulting `dsp->ctl_list` into lookup and identity checks, so it validates both control creation and the metadata later consumed by cache, runtime I/O, and firmware-selection logic.
- `cs_dsp_get_ctl()` integration is important: the parse tests confirm that lookup behavior depends on active firmware selection and full control-name comparison semantics.
- The file provides upstream signal for the cache suite in `cs_dsp_test_control_cache.c`; if parsing produces wrong flags, names, or identity keys, many cache tests would fail secondarily.

## Risks
- The parser behavior differs materially between WMFW v1 and v2/v3, especially around naming and multi-control support. Any attempt to unify formats risks subtle regressions that only show up in specific suite variants.
- Variable-length string handling is a major correctness boundary. Off-by-one errors or padding mistakes could silently shift later fields; these tests catch that, but only for encoded shapes generated by the mock builder.
- Illegal type/flag validation is rule-heavy and easy to desynchronize from production expectations if the control-type contract changes.
- Lookup tests rely on manual locking around `cs_dsp_get_ctl()`. If lookup locking rules or call expectations change, test code may need coordinated updates.
- ZM coverage is conditionally skipped when the mock DSP lacks ZM, leaving a partial matrix in some environments.

## Test and Build Signals
- Registered as five slow KUnit suites:
  - `cs_dsp_ctl_parse_wmfwV3_halo`
  - `cs_dsp_ctl_parse_wmfwV1_adsp2_32bit`
  - `cs_dsp_ctl_parse_wmfwV2_adsp2_32bit`
  - `cs_dsp_ctl_parse_wmfwV1_adsp2_16bit`
  - `cs_dsp_ctl_parse_wmfwV2_adsp2_16bit`
- Suite split reflects parser feature differences:
  - v1 suite focuses on unnamed controls plus core field parsing and uniqueness
  - v2/v3 suite adds short-name parsing, ignored variable-length fields, alignment coverage, lookup tests, illegal type/flag rejection, and v2-specific reload/name-comparison regressions
- Parameter matrices provide strong boundary coverage:
  - wide offset range including `0xfffe` and `0xffff`
  - large length case `0xf000`
  - broad legal and illegal flag combinations
- The file is pure test code; build signal is successful KUnit compile/link, and execution signal is whether the parser and lookup contracts survive across the five registered environments.
