# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_bin_error.c

## Purpose

This file is the negative-test companion to the successful bin-loading suite. It verifies that `cs_dsp_power_up()` rejects malformed coefficient-bin input, tolerates unknown but skippable block types, and handles truncation or corrupted length fields safely across Halo, 32-bit ADSP2, and 16-bit ADSP2 configurations.

The emphasis is parser hardening. The tests probe header validation, magic checking, core-type matching, per-block truncation, and nonsensical payload lengths that could otherwise lead to out-of-bounds reads or incorrect acceptance of invalid firmware blobs.

## Important APIs And Data Structures

- `struct cs_dsp_test_local`
  Stores the mock bin builder, generated XM header, WMFW builder, generated WMFW firmware, and WMFW version for the active test instance.
- `struct cs_dsp_bin_test_param`
  Simple parameter object that selects a coefficient block type for the block-truncation and bad-length tests.
- `cs_dsp_bin_err_test_mock_algs[]`
  Single-algorithm definition used to ensure the XM header and mock bin remain minimally valid while one specific malformed property is varied.
- `struct wmfw_coeff_hdr`
  Used directly by tests to corrupt header magic, header length, and core version fields after generating an otherwise valid mock bin.
- `struct wmfw_coeff_item`
  Used to locate and tamper with a generated block header so tests can inject impossible payload lengths.
- `cs_dsp_mock_bin_add_raw_block()`
  The most important builder API in this file. It allows creation of arbitrary block types, including illegal or unknown ones, without higher-level validation.
- `cs_dsp_can_emit_message`
  Statically stubbed by `cs_dsp_bin_err_test_can_emit_message_hook()` so parser-failure tests do not flood logs.

## Control Flow

The suite uses a common initialization path in `cs_dsp_bin_err_test_common_init()`:

1. Allocate `struct cs_dsp_test` and file-local state.
2. Register a fake device and attach it to the DSP object.
3. Initialize the mock regmap.
4. Build a synthetic XM header for one algorithm.
5. Build a mock WMFW image containing that XM header as a data block.
6. Create a mock bin builder using the firmware version from the XM header.
7. Allocate an empty `client_ops` structure and initialize the DSP via `cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`.
8. Register cleanup and suppress parser logging.

Each test then mutates one property of the generated bin:

- `bin_load_with_unknown_blocks()` prepends several unknown block types, then appends one valid YM payload and proves the valid payload still loads.
- `bin_err_wrong_magic()` corrupts the first four bytes of the bin header with several invalid signatures and expects `cs_dsp_power_up()` to fail each time.
- `bin_err_too_short_for_header()` repeatedly shortens the firmware blob so it no longer contains a complete header.
- `bin_err_bad_header_length()` writes illegal values into `wmfw_coeff_hdr.len`, including too-small, slightly too-large, and huge boundary values.
- `bin_err_bad_core_type()` changes `core_ver` to incompatible DSP-type values.
- `bin_too_short_for_block_header()` appends a block and then shrinks the file through the block-header area.
- `bin_too_short_for_block_payload()` appends a payload-bearing block and repeatedly truncates through the payload bytes.
- `bin_block_payload_len_garbage()` locates the generated block descriptor and overwrites its `len` with garbage values such as `0x7fffffff` and `0xffffffff`.

All failure-oriented cases first perform a sanity check that loading the dummy WMFW without a bin succeeds. That is a useful control, because it isolates the subsequent failure to the manipulated bin rather than the general DSP setup.

The parameterized block-type tests intentionally include valid-looking non-data types (`WMFW_INFO_TEXT`, `WMFW_METADATA`), memory-region block identifiers (`WMFW_ADSP2_PM`, `WMFW_ADSP2_XM`), and clearly illegal values (`0x33`, `0xf500`, `0xc000`). That broadens parser hardening across both recognized and unrecognized block namespaces.

## Dependencies

- KUnit core plus static stubbing support.
- `cs_dsp` public/private headers and Cirrus test utilities.
- `wmfw.h` layout definitions for direct header and block mutation.
- Kernel memory/string helpers, `regmap`, and `vmalloc` support.

This file depends on the mock builders generating structurally valid starting binaries. The negative coverage comes from targeted mutation after generation, not from manually hand-assembling complete bins.

## Integration Points

- Main integration target is `cs_dsp_power_up()` as the coefficient-bin parser and loader.
- Initialization paths exercise `cs_dsp_adsp2_init()` and `cs_dsp_halo_init()` just enough to make parser execution realistic for each DSP family.
- `bin_load_with_unknown_blocks()` specifically checks the integration rule that unsupported block types should be skipped rather than treated as fatal when the remainder of the bin is valid.
- Direct mutation of `wmfw_coeff_hdr` and `wmfw_coeff_item` means the tests are tightly coupled to the current on-wire firmware format definitions in `wmfw.h`.

## Risks

- The tests assert failure with `KUNIT_EXPECT_LT(..., 0)` but do not pin exact errno values. That makes the suite resilient to internal refactors but less precise about which failure path triggered.
- Because the file mutates in-memory firmware blobs after generation, structure layout changes in `wmfw.h` can silently invalidate assumptions if the tests are not updated.
- Only one synthetic algorithm is used. That is sufficient for parser-hardening goals, but it does not cover malformed multi-algorithm ordering interactions.
- Unknown-block acceptance is only validated in one success case; future behavior changes around block skipping versus rejection could require more targeted cases.

## Test And Build Signals

- Registered as three slow KUnit suites: `cs_dsp_bin_err_halo`, `cs_dsp_bin_err_adsp2_32bit`, and `cs_dsp_bin_err_adsp2_16bit`.
- All suites share the same case list, which signals that the parser error-handling contract is intended to be uniform across these DSP variants.
- The explicit `DEBUG`-gated `cs_dsp_can_emit_message` stub indicates these tests are expected to trigger substantial error logging in normal code paths.
- The initial no-bin sanity checks are useful build/test signals: if those begin failing, the regression is in base firmware loading or initialization rather than the malformed-bin logic under study.
