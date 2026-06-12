# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_mock_bin.c

## Purpose
This file provides a KUnit helper for constructing synthetic WMDR coefficient/bin firmware blobs for `cs_dsp` tests. It lets tests build headers, info/name blocks, raw coefficient blocks, and patch blocks with 16-bit or 32-bit offsets.

## Important APIs/Data Structures
- `struct cs_dsp_mock_bin_builder` stores the KUnit/private context, vmalloc buffer, current write pointer, and byte count.
- `cs_dsp_mock_bin_init()` creates a builder and writes a `wmfw_coeff_hdr`.
- `cs_dsp_mock_bin_get_firmware()` wraps the buffer as `struct firmware`.
- `cs_dsp_mock_bin_add_raw_block()` appends a `wmfw_coeff_item`.
- `cs_dsp_mock_bin_add_info()` and `cs_dsp_mock_bin_add_name()` append padded text blocks.
- `cs_dsp_mock_bin_add_patch()` appends a normal patch block.
- `cs_dsp_mock_bin_add_patch_off32()` appends a patch block with the long-offset type marker.

## Control Flow
Initialization allocates the builder from KUnit memory, allocates a fixed 32 KiB vmalloc buffer, registers a KUnit cleanup action for that buffer, writes the WMDR magic and header fields, and positions `write_p` at the header data area. Block append helpers assert that the write fits in the fixed buffer, populate the coefficient item fields in little endian, copy optional payload bytes, and advance `write_p`/`bytes_used`. Text helpers pad strings to four-byte alignment before appending. The firmware wrapper points directly at the builder buffer and reports the current byte count.

## Dependencies
The file depends on KUnit assertions/resources, Linux firmware structures, Cirrus WMFW coefficient structures, overflow/math helpers, vmalloc, and `cs_dsp_test_utils.h`.

## Integration Points
The exported helpers live in namespace `FW_CS_DSP_KUNIT_TEST_UTILS` and are linked into `cs_dsp_test_utils.o`. KUnit tests use them to drive `cs_dsp_load_coeff()` and coefficient parsing/error paths without external firmware files.

## Risks
The builder uses a fixed-size buffer and KUnit assertions instead of recoverable errors, which is appropriate for tests but fatal to the current test case on overflow. `cs_dsp_mock_bin_add_name_or_info()` ignores its `type` parameter and always calls `cs_dsp_mock_bin_add_raw_block()` with `WMFW_INFO_TEXT`, so name blocks are not distinguished by that helper as written. Payload length for patch helpers must be a multiple of four or the test asserts.

## Test/Build Signals
The file builds as part of `CONFIG_FW_CS_DSP_KUNIT_TEST_UTILS`. Good signals are generated `struct firmware` objects with WMDR magic, correct revision/version fields, aligned text block lengths, correct long-offset marker behavior, and KUnit coverage in bin parsing and bin error test objects.
