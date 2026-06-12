# Research: sources/linux/sound/soc/codecs/sigmadsp-i2c.c

## Purpose
`sigmadsp-i2c.c` provides an I2C transport wrapper for the generic SigmaDSP firmware loader. It initializes a `struct sigmadsp` and installs raw I2C read/write callbacks that address SigmaDSP memory/registers with 16-bit big-endian addresses.

## Important APIs/Data Structures
The public API is `devm_sigmadsp_init_i2c()`, exported with `EXPORT_SYMBOL_GPL`. Internal callbacks `sigmadsp_write_i2c()` and `sigmadsp_read_i2c()` match the transport function pointers stored in `struct sigmadsp`. Writes allocate a DMA-capable buffer containing two address bytes plus payload; reads use a two-message I2C transfer for address write followed by data read.

## Control Flow
Client drivers call `devm_sigmadsp_init_i2c(client, ops, firmware_name)`. The function delegates firmware loading and allocation to `devm_sigmadsp_init()`, then stores the I2C client as `control_data` and assigns transport callbacks. Later, SigmaDSP core setup/control paths call these callbacks to write firmware blocks or read/write ALSA control bytes.

## Dependencies
The file depends on Linux I2C APIs, unaligned big-endian helpers, dynamic allocation, module export support, and `sigmadsp.h`. It relies on `sigmadsp.c` for firmware parsing, control creation, samplerate setup, and devres cleanup.

## Integration Points
Codec drivers with SigmaDSP devices on I2C use this wrapper instead of writing transport glue themselves. It integrates with the core by setting `sigmadsp->control_data`, `sigmadsp->write`, and `sigmadsp->read` after successful firmware load.

## Risks
`sigmadsp_write_i2c()` treats any non-negative `i2c_master_send()` return as success, without checking that all bytes were written. Large writes allocate per transaction and depend on `GFP_DMA`. Address width is fixed at 16 bits, so devices with different addressing need another transport. Read transfers correctly reject partial message completion.

## Test/Build Signals
Build validation requires I2C and SigmaDSP core symbols. Runtime signals include successful firmware load through `devm_sigmadsp_init()`, I2C writes of address+payload blocks, readback controls using two-message transfers, and error propagation for failed I2C transactions.

