# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_wmfw.c

## Purpose
This file is the main positive-path KUnit suite for Cirrus `wmfw` firmware downloads into `cs_dsp`. It verifies that firmware data blocks are parsed and written into the correct DSP register regions for both ADSP2 and HALO targets, including unpacked memories, packed HALO XM/YM/PM encodings, sparse ordering, and mixed packed/unpacked trailing or leading fragments. It also confirms that informational `WMFW_INFO_TEXT` blocks are tolerated without breaking payload loading.

## Important APIs and Data Structures
- `struct cs_dsp_test_local`: per-test state containing the synthesized XM header, wmfw builder, and selected wmfw version.
- `struct cs_dsp_wmfw_test_param`: parameter type used to vary block counts and memory types across KUnit matrices.
- `cs_dsp_wmfw_test_mock_algs[]`: minimal algorithm list used only to construct the mandatory XM header expected by the loader.
- Mock-builder and regmap helpers from `cs_dsp_test_utils` drive all firmware construction and readback verification.
- Core APIs under test: `cs_dsp_power_up()` for parsing/downloading firmware and `cs_dsp_remove()` for teardown.
- `kunit_activate_static_stub(test, cs_dsp_can_emit_message, ...)` suppresses noisy `dev_info()` output during the large test matrix unless `DEBUG` is enabled.

## Control Flow
`cs_dsp_wmfw_test_common_init()` constructs the fixture: it allocates the test container, registers a KUnit device, installs a mock regmap, creates a required XM header blob, initializes a wmfw builder already containing that XM block, initializes the DSP backend (`cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`), and installs teardown plus a static stub for log suppression.

Most test bodies then follow this pattern:
1. Compute payload sizes in bytes and DSP words using `cs_dsp_mock_reg_block_length_*()` helpers.
2. Generate random payload bytes.
3. Add one or more firmware data blocks, sometimes intentionally unordered or split between packed and unpacked representations.
4. Materialize the firmware blob via `cs_dsp_mock_wmfw_get_firmware()`.
5. Call `cs_dsp_power_up()` and read back raw register contents from the expected region addresses.
6. Drop the expected cache writes and assert the mock regmap is clean.

Representative groups:
- `wmfw_write_xm_header_unpacked()` checks the loader writes the mandatory XM header into unpacked XM.
- `wmfw_write_one_payload()`, `wmfw_write_multiple_oneblock_payloads()`, and the reverse-order variant verify one or many blocks of a single memory type.
- `wmfw_write_multiple_payloads_sparse_unordered()` verifies that block order in the file does not prevent correct placement at sparse offsets.
- `wmfw_write_all_unpacked_pm()` and `wmfw_write_all_packed_pm()` test full-region PM writes for ADSP2 and HALO representations.
- `wmfw_write_multiple_unpacked_mem()` and `wmfw_write_multiple_packed_unpacked_mem()` mix regions and offsets to validate address computation across memory types.
- The `wmfw_write_packed_*_unpacked_{trailing,leading}` family stresses HALO packed XM/YM behavior when data spans packed-block multiples plus 1-3 unpacked trailing or leading DSP words.
- `wmfw_load_with_info()` inserts several info blocks around payload blocks and verifies the loader still writes both payload regions correctly.

The suite registration at the bottom splits coverage by DSP type and wmfw version: HALO uses wmfw v3, while ADSP2 runs v0/v1/v2 in both 16-bit and 32-bit register-width configurations.

## Dependencies
- KUnit, static stubs, regmap, random-byte support, vmalloc, and device helpers.
- Public Cirrus firmware headers `cs_dsp.h`, `wmfw.h`, and the test utility header.
- Internal `../cs_dsp.h` for the `cs_dsp_can_emit_message` hook and lower-level DSP initialization details.
- Mock region descriptors such as `cs_dsp_mock_halo_dsp1_regions` and `cs_dsp_mock_adsp2_*_regions`.

## Integration Points
- This file is a direct regression suite for the production `cs_dsp_power_up()` downloader and its memory-region decoding rules.
- It complements `cs_dsp_test_wmfw_error.c`: this file covers accepted firmware layouts while the error suite covers malformed images.
- The suite relies on the shared KUnit module shell in `cs_dsp_tests.c` and imported namespaces from the Cirrus test utility package.
- The packed/unpacked HALO tests exercise logic that bridges firmware-level block types to underlying regmap address spaces, making this file a key signal for memory-format regressions.

## Risks
- The packed-memory tests depend on mock helper math for block sizes, stride, and DSP-word translations; if the helpers encode the same bug as production code, false confidence is possible.
- Readback checks validate final bytes at expected addresses but do not inspect intermediate loader decisions, so some parser-path issues could remain masked if they still produce the right final image.
- The large parameter matrices concentrate on transfer sizes and offsets, but they do not test malformed overlap between blocks or concurrent downloads.
- `wmfw_load_with_info()` proves info blocks are skippable/consumable, but it does not assert emitted log content, only functional survival.

## Test/Build Signals
- Strong KUnit coverage: seven slow suites are registered across HALO and ADSP2 version/register-width combinations.
- The file should compile only when Cirrus KUnit test infrastructure and static-stub support are enabled.
- Nearly every success path finishes by dropping expected writes and asserting a clean regmap cache, which doubles as an “unexpected write” detector.
- Failures typically surface as `cs_dsp_power_up()` returning a nonzero error or raw register bytes not matching the synthetic payloads.
