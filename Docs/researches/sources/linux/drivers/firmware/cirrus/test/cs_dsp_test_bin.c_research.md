# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_bin.c

## Purpose

This file is a large KUnit coverage matrix for successful `cs_dsp` coefficient-bin loading. Its core job is to verify that `cs_dsp_power_up()` parses mock WMDR/WMFW coefficient payloads correctly and writes the expected values into mocked DSP memory for both ADSP2 and Halo targets. The tests cover simple single-word writes, multiword writes, writes across multiple algorithms and memories, Halo packed-memory layouts, long-offset block formats, and name/info metadata blocks.

The file also validates an important negative signal indirectly: after each expected write is removed from the mock regmap cache, the cache must be clean. That turns the mocked regmap into an assertion surface for unexpected side effects during bin parsing.

## Important APIs And Data Structures

- `struct cs_dsp_test_local`
  Holds the mock bin builder, mock WMFW builder, and generated dummy WMFW firmware object used by each test instance.
- `struct bin_test_param`
  Parameter block that selects target memory region, DSP-word offset, algorithm index, and the patch-emitter function. The `add_patch` callback is what lets the same test logic exercise both short-offset and long-offset WMDR blocks.
- `bin_test_mock_algs[]`
  Defines four synthetic algorithms with fixed IDs, version numbers, and per-memory sizes. These definitions drive XM header generation and algorithm-relative address resolution throughout the suite.
- `cs_dsp_mock_bin_add_patch()` / `cs_dsp_mock_bin_add_patch_off32()`
  Mock bin emitters for standard and 32-bit-offset patch blocks.
- `cs_dsp_mock_xm_header_get_alg_base_in_words()`
  Resolves the per-algorithm base address in DSP-word units so tests can translate logical offsets into expected register addresses.
- `cs_dsp_mock_base_addr_for_mem()`, `cs_dsp_mock_reg_addr_inc_per_unpacked_word()`, `cs_dsp_mock_packed_to_unpacked_mem_type()`
  Helper APIs that abstract DSP-family-specific addressing and packed-vs-unpacked memory mapping.
- `regmap_raw_read()`, `cs_dsp_mock_regmap_drop_range()`, `cs_dsp_mock_regmap_drop_bytes()`, `cs_dsp_mock_regmap_is_dirty()`
  Used to verify data placement and prove that no extra writes occurred.
- `_num_words_to_num_packed_regs()`
  Local helper encapsulating Halo packed-memory translation: four DSP words map to three packed registers.

## Control Flow

Most tests follow the same pattern:

1. Generate random payload data.
2. Compute algorithm-relative and register-relative destination addresses from `bin_test_param`.
3. Emit one or more mock patch blocks into `priv->local->bin_builder`.
4. Materialize a firmware blob with `cs_dsp_mock_bin_get_firmware()`.
5. Call `cs_dsp_power_up()` with the dummy WMFW and generated bin.
6. Read back the affected registers with `regmap_raw_read()`.
7. Compare the readback against the generated payload with `KUNIT_EXPECT_EQ()` or `KUNIT_EXPECT_MEMEQ()`.
8. Drop the known-good writes from the regmap cache, also remove the XM header cache footprint, and assert the cache is no longer dirty.

The functional coverage is split into a few broad groups:

- Unpacked-memory cases: single-word, contiguous multiword, multiple one-word blocks, unordered blocks, sparse blocks, multi-memory writes, and multi-algorithm writes.
- Halo packed-memory cases: one packed block, packed block plus trailing unpacked words, leading unpacked words before a packed boundary, multiple packed blocks, sparse/unordered packed writes, mixed packed and unpacked random layouts, and multi-algorithm/multi-memory packed scenarios.
- Metadata case: `bin_patch_name_and_info()` ensures name/info blocks can coexist with real patch blocks without preventing the actual memory write.

Initialization is centralized in `cs_dsp_bin_test_common_init()`. It allocates `struct cs_dsp_test`, creates a fake device, initializes the mock regmap, builds and writes a synthetic XM header into regmap state, creates the mock bin and dummy WMFW builders, initializes either the ADSP2 or Halo DSP implementation, registers `cs_dsp_remove()` as cleanup, and stubs out noisy log emission via `cs_dsp_can_emit_message`.

The file then fans out into four KUnit suites:

- `cs_dsp_bin_halo`
- `cs_dsp_bin_halo_wmdr_v3`
- `cs_dsp_bin_adsp2_32bit`
- `cs_dsp_bin_adsp2_16bit`

Those suites share test bodies but vary target DSP type, register layout, and WMDR version support.

## Dependencies

- KUnit infrastructure: `<kunit/device.h>`, `<kunit/resource.h>`, `<kunit/static_stub.h>`, `<kunit/test.h>`.
- DSP public and private interfaces: `<linux/firmware/cirrus/cs_dsp.h>`, `../cs_dsp.h`.
- Cirrus test utilities: `<linux/firmware/cirrus/cs_dsp_test_utils.h>`.
- WMFW/WMDR structures and constants: `<linux/firmware/cirrus/wmfw.h>`.
- Kernel helpers: `regmap`, random data generation, `round_up()`, build-time assertions.

Although the file itself is a test, it depends heavily on the behavior of the mock firmware builders and address-conversion helpers provided by `cs_dsp_test_utils`. The test logic assumes those helpers correctly model ADSP2 and Halo addressing differences; if the helpers are wrong, the suite can mask real parser bugs or report false failures.

## Integration Points

- Exercises `cs_dsp_power_up()` as the main entry point for bin loading.
- Indirectly validates `cs_dsp_adsp2_init()` and `cs_dsp_halo_init()` because all suites use one of those initializers before loading firmware.
- Uses the same mock XM header layout that production code consumes to resolve algorithm-relative patch destinations.
- Covers both legacy and newer coefficient block encodings through the short-offset and long-offset patch emitters.
- Verifies that metadata-only blocks such as name/info records are skipped appropriately while still allowing subsequent writable blocks to apply.

This file is therefore an integration test between the bin parser, DSP-family-specific address mapping, and the regmap write layer rather than a pure unit test of isolated helper functions.

## Risks

- The file is intentionally combinatorial. Adding new memory encodings or DSP families can make coverage drift if the parameter tables are not updated consistently.
- Packed-memory tests rely on a subtle mapping between DSP words, packed-register indices, and unpacked fallback regions. Off-by-one mistakes in either the product code or the mock helpers are easy to make.
- The cache-cleanliness assertion is strong but brittle: any legitimate new side effect in `cs_dsp_power_up()` would require corresponding test updates.
- Random payload generation improves data realism but can make low-level debugging less immediately readable when a failure occurs.
- Long-offset coverage is only present in the Halo WMDR v3 suite. If ADSP2 or future formats gain similar behavior, this file would need explicit extension rather than relying on current assumptions.

## Test And Build Signals

- Registered as four KUnit suites via `kunit_test_suites(...)`.
- All suites are marked `KUNIT_SPEED_SLOW`, which signals that the matrix is intentionally broad and heavier than typical unit tests.
- The Halo WMDR v3 suite is the only one that exercises `cs_dsp_mock_bin_add_patch_off32()` with offsets beyond `0xffff`, so failures there specifically point at long-offset handling.
- ADSP2 suites omit the Halo packed-memory tests, which indicates those scenarios are not expected to apply to unpacked ADSP2 register layouts.
- The presence of `bin_patch_name_and_info()` gives a direct signal that metadata parsing is expected to be non-fatal and non-writing.
