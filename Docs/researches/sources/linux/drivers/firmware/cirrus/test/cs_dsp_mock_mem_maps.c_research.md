# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_mock_mem_maps.c

## Purpose
This file provides mock DSP memory maps and helper routines for `cs_dsp` KUnit tests. It models Halo and ADSP2 memory regions, calculates register/DSP-word geometry, builds mock firmware XM headers with algorithm descriptors, and writes those headers into the mock regmap.

## Important APIs/Data Structures
- Exported region arrays: `cs_dsp_mock_halo_dsp1_regions`, `cs_dsp_mock_adsp2_32bit_dsp1_regions`, and `cs_dsp_mock_adsp2_16bit_dsp1_regions`.
- Matching region-size arrays terminate with zero and are used by `cs_dsp_mock_count_regions()` and `cs_dsp_mock_size_of_region()`.
- Address/geometry helpers include `cs_dsp_mock_base_addr_for_mem()`, `cs_dsp_mock_reg_addr_inc_per_unpacked_word()`, `cs_dsp_mock_reg_block_length_bytes()`, `cs_dsp_mock_reg_block_length_registers()`, `cs_dsp_mock_reg_block_length_dsp_words()`, `cs_dsp_mock_has_zm()`, `cs_dsp_mock_packed_to_unpacked_mem_type()`, and `cs_dsp_mock_num_dsp_words_to_num_packed_regs()`.
- XM header helpers include `cs_dsp_create_mock_xm_header()`, `cs_dsp_mock_xm_header_write_to_regmap()`, `cs_dsp_mock_xm_header_get_alg_base_in_words()`, `cs_dsp_mock_xm_header_get_fw_version()`, and `cs_dsp_mock_xm_header_drop_from_regmap_cache()`.

## Control Flow
Tests select a region array for the target DSP type and revision. Geometry helpers then compute expected register ranges and access block sizes from that memory map and the regmap value width. `cs_dsp_create_mock_xm_header()` allocates a KUnit-managed blob, copies a template ADSP2 or Halo firmware ID header, appends algorithm descriptors from test definitions, auto-allocates bases when definitions omit them, and writes the `0xbedead` terminator. `cs_dsp_mock_xm_header_write_to_regmap()` writes the generated blob to the XM base address. Lookup helpers later scan the regmap algorithm list to retrieve expected base addresses.

## Dependencies
The file depends on KUnit, regmap, Cirrus DSP/WMFW types, `cs_dsp_test_utils.h`, endian helpers, and math helpers. It relies on the mock regmap from `cs_dsp_mock_regmap.c` for cache-backed reads and writes.

## Integration Points
All exported symbols use namespace `FW_CS_DSP_KUNIT_TEST_UTILS`. They are consumed by KUnit tests that need realistic algorithm headers and memory-address math to verify firmware loading, coefficient placement, and control parsing for ADSP2 and Halo variants.

## Risks
The mock region-size arrays must stay in the same order as their region arrays; mismatches would produce misleading tests. Some helpers use `KUNIT_FAIL()` for unexpected DSP/memory types and return fallback values, so a test may continue after recording a failure. Algorithm base auto-allocation arithmetic is specific to the mock assumptions and may not match every real firmware layout. Header cache-dropping uses byte/register conversions that differ between ADSP2 and Halo and is easy to regress.

## Test/Build Signals
This file builds into `cs_dsp_test_utils.o`. Useful validation includes tests that create ADSP2 16-bit, ADSP2 32-bit, and Halo DSPs, write mock XM headers, discover algorithms through `cs_dsp` setup code, and confirm address/length conversions for packed and unpacked memories.
