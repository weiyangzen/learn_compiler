# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_mock_wmfw.c

## Purpose
This file provides KUnit helpers for constructing synthetic WMFW firmware files for `cs_dsp` tests. It builds core headers, info/data blocks, algorithm info blocks, coefficient descriptors, and `struct firmware` wrappers for ADSP2 and Halo test DSPs.

## Important APIs/Data Structures
- `struct cs_dsp_mock_wmfw_builder` tracks test context, format version, vmalloc buffer, current write pointer, bytes used, active algorithm-data block, and coefficient count.
- `cs_dsp_mock_wmfw_init()` creates a builder and initializes the WMFW header for the target DSP.
- `cs_dsp_mock_wmfw_format_version()` returns the builder format.
- `cs_dsp_mock_wmfw_get_firmware()` wraps builder data as `struct firmware`.
- `cs_dsp_mock_wmfw_add_raw_block()`, `cs_dsp_mock_wmfw_add_info()`, and `cs_dsp_mock_wmfw_add_data_block()` append normal WMFW regions.
- `cs_dsp_mock_wmfw_start_alg_info_block()`, `cs_dsp_mock_wmfw_add_coeff_desc()`, and `cs_dsp_mock_wmfw_end_alg_info_block()` build algorithm-data blocks for format v1 and later formats.
- Local packed string structures model short and long WMFW string encodings.

## Control Flow
Initialization chooses a default format if the caller passes a negative version: ADSP2 defaults to v2 and other supported types default to v3. It allocates a 128 KiB vmalloc buffer with KUnit cleanup and writes a `WMFW` header, ADSP2-size block, and footer via `cs_dsp_init_adsp2_halo_wmfw()`. Raw block helpers append a `wmfw_region` header plus payload. Info strings are padded to four-byte alignment. Data blocks assert four-byte payload alignment.

Algorithm block construction is stateful. `cs_dsp_mock_wmfw_start_alg_info_block()` reserves and writes the algorithm header according to format version, records the region start, and resets the coefficient count. `cs_dsp_mock_wmfw_add_coeff_desc()` appends coefficient descriptors in v1 fixed-struct format or newer variable-string format. `cs_dsp_mock_wmfw_end_alg_info_block()` backfills the region length and coefficient count, then clears the active block pointer.

## Dependencies
The file depends on KUnit resources/assertions, firmware and WMFW structures, Cirrus test utilities, vmalloc, string helpers, math/overflow helpers, and the target `struct cs_dsp` fields exposed through `struct cs_dsp_test`.

## Integration Points
Exports use namespace `FW_CS_DSP_KUNIT_TEST_UTILS`. The helpers are consumed by WMFW parsing, control parsing, callback, and error tests so they can feed `cs_dsp_load()` with precise valid or malformed firmware layouts.

## Risks
The builder uses KUnit assertions for bounds and validity instead of returning recoverable errors. Format-specific string packing is subtle; mismatched length or alignment calculations would cause tests to validate the wrong parser behavior. Format v0 intentionally cannot create algorithm blocks. The initial header helper covers ADSP2 and Halo paths; unsupported DSP types leave less initialized state.

## Test/Build Signals
This file builds into `cs_dsp_test_utils.o`. Good signals include generated WMFW blobs with correct magic, header length, core id, sizes, timestamp footer placement, data block alignment, coefficient counts, and parser coverage across v1, v2, and v3 style algorithm metadata.
