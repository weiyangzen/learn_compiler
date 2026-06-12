# Research: sources/linux/arch/mips/cavium-octeon/executive/octeon-model.c

## Purpose
Decodes chip ID and fuse state into a human-readable Octeon model string and publishes feature bits such as hardware crypto availability.

## Important APIs/Data Structures
- `enum octeon_feature_bits __octeon_feature_bits __read_mostly`: exported feature bitmap.
- `static uint8_t cvmx_fuse_read_byte(int byte_addr)`: serial fuse-reader helper through `CVMX_MIO_FUS_RCMD`.
- `static const char *octeon_model_get_string_buffer(uint32_t chip_id, char *buffer)`: full decode engine.
- `const char *octeon_model_get_string(uint32_t chip_id)`: exported wrapper with a static buffer.

## Control Flow
The decode routine reads model-relevant fuse registers, core count, cache-disabling fuse state, and current clock rate. It infers a default suffix from crypto/DFA/ZIP availability, sets `OCTEON_HAS_CRYPTO` when appropriate, derives a generic pass string and core-model suffix from the chip ID and core count, then enters a large family switch to apply model-specific overrides for CN3XXX through CN78XX/CN75XX/CN73XX generations. After family-specific adjustments it optionally reads fuse-encoded marketing model overrides and finally formats a string of the form `CN<family><core_model>p<pass>-<mhz>-<suffix>`.

## Dependencies
Uses model-test macros, fuse and clock CSRs, `cvmx_octeon_num_cores()`, `octeon_get_clock_rate()`, and string helpers such as `sprintf()` and `strscpy()`.

## Integration Points
Platform-identification and diagnostics code can use this file to display human-readable chip names. The feature bitmap it updates is also a low-level capability signal for other code.

## Risks
The logic is deeply table-driven and fuse-dependent, so new silicon revisions require source updates. Some pass/family mappings are special cases with comments indicating historical irregularities. The public wrapper uses a single static buffer, making it unsuitable for concurrent callers that require persistent independent strings.

## Test/Build Signals
Practical validation comes from the returned model string matching known hardware markings and from `__octeon_feature_bits` correctly reflecting crypto capability. There are no runtime warnings in normal decode paths.
