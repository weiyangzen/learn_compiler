# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_wmfw_error.c

## Purpose
This file is the negative-path companion to the Cirrus `wmfw` loader tests. It builds malformed or borderline firmware images and checks that `cs_dsp_power_up()` either rejects them with the expected error code or safely ignores unknown-but-skippable content. Coverage spans corrupt headers, truncated block headers and payloads, invalid length fields, mismatched core types, malformed algorithm-info sections, and malformed coefficient metadata across wmfw versions 0 through 3.

## Important APIs and Data Structures
- `struct cs_dsp_test_local`: stores the mock XM header, wmfw builder, and selected wmfw version.
- `struct cs_dsp_wmfw_test_param`: here it carries a `block_type` used to vary valid and invalid block encodings.
- `cs_dsp_wmfw_err_test_mock_algs[]`: minimal algorithm list used to prebuild a valid XM header.
- `mock_coeff_template`: a baseline control descriptor used when malformed algorithm/coefficient metadata still needs a nominal coefficient.
- Firmware-format structures inspected or mutated directly: `struct wmfw_header`, `struct wmfw_region`, and version-specific algorithm metadata structs such as `struct wmfw_adsp_alg_data`.
- Test setup again relies on `cs_dsp_test_utils` to synthesize blobs and mock register state.

## Control Flow
`cs_dsp_wmfw_err_test_common_init()` constructs the fixture similarly to the positive suite, but with one key difference: it prewrites the XM header straight into the mock regmap with `cs_dsp_mock_xm_header_write_to_regmap()` so malformed test firmware does not need to carry a valid XM payload. It then initializes the DSP backend, registers teardown, and suppresses error-log chatter through a static stub.

Each test mutates a valid synthesized wmfw in a focused way, then drives `cs_dsp_power_up()`:
- `wmfw_load_with_unknown_blocks()` shows that unknown raw blocks are skipped as long as a later valid data block exists.
- `wmfw_err_wrong_magic()`, `wmfw_err_too_short_for_header()`, `wmfw_err_bad_header_length()`, and `wmfw_err_bad_core_type()` corrupt top-level header fields and expect failure, commonly `-EOVERFLOW` for size issues.
- `wmfw_too_short_for_block_header()` and `wmfw_too_short_for_block_payload()` shorten the file progressively to prove block parsing rejects truncation.
- `wmfw_block_payload_len_garbage()` overwrites region length fields with huge or nonsensical values and expects overflow rejection.
- `wmfw_too_short_for_alg_header()` truncates algorithm-info blocks.
- `wmfw_v1_alg_name_unterminated()` is a special robustness test: it removes the NUL terminator from the v1 algorithm name and expects the loader not to walk off the fixed array; success is inferred by successful load plus a created control with `subname_len == 0`.
- The v2+ tests (`wmfw_v2_alg_name_exceeds_block()`, `wmfw_v2_alg_description_exceeds_block()`, `wmfw_v2_coeff_*`) push string extents, descriptor counts, and block sizes beyond containing block bounds and expect parsing failure.

The file parameterizes valid block types separately for ADSP2 and HALO, and invalid block types independently. It then composes four suite-level case tables:
- v0: header and raw block robustness only.
- v1: adds v1 algorithm/coefficient metadata checks.
- v2: adds v2 metadata-length checks.
- v3/HALO: reuses the v2-style metadata checks with HALO-valid block types.

## Dependencies
- KUnit, static stubs, regmap, random data, and device helpers.
- Cirrus firmware headers and test utilities.
- Internal `../cs_dsp.h` for message suppression hooks.
- Firmware structure definitions from `wmfw.h` are used directly for in-place corruption of the generated blob.

## Integration Points
- This suite is an integration test for the production `cs_dsp_power_up()` parser’s defensive handling of malformed firmware files.
- It complements `cs_dsp_test_wmfw.c`: together they form the acceptance and rejection envelope for the loader.
- The tests also indirectly validate hardening features such as bounded string parsing under `FORTIFY_STRING`, especially in `wmfw_v1_alg_name_unterminated()`.
- Registration through `kunit_test_suites(...)` makes the file part of the same Cirrus KUnit module umbrella exported by `cs_dsp_tests.c`.

## Risks
- Some tests assert only “negative return” rather than a precise errno, which is appropriate for robustness but weaker as an API contract.
- Because the suite mutates in-memory firmware blobs directly, it assumes structure layout and endianness helpers stay aligned with the production parser.
- Unknown-block acceptance is tested only with a simple valid-payload follow-up path; interactions with more complex file contents are outside this file’s scope.
- The suite checks parser safety and error reporting but not post-failure cleanup side effects such as partially initialized state or leaked controls.

## Test/Build Signals
- Seven slow KUnit suites are registered: HALO v3 plus ADSP2 v0/v1/v2 in both 16-bit and 32-bit modes.
- Success signals are mostly expected `cs_dsp_power_up()` failures on malformed inputs and at least one positive sanity-load before corruption in each scenario.
- The file depends on Cirrus KUnit mocks and firmware-structure visibility at build time.
- The dedicated robustness case for unterminated names is especially useful under fortified kernel builds because it turns latent out-of-bounds string scanning into a deterministic test signal.
