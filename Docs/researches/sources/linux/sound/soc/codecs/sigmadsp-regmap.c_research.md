# Research: sources/linux/sound/soc/codecs/sigmadsp-regmap.c

## Purpose
`sigmadsp-regmap.c` provides a regmap transport wrapper for the generic SigmaDSP firmware loader. It lets codec drivers use an existing regmap for raw SigmaDSP firmware and control transfers.

## Important APIs/Data Structures
The exported API is `devm_sigmadsp_init_regmap()`. Internal callbacks `sigmadsp_write_regmap()` and `sigmadsp_read_regmap()` call `regmap_raw_write()` and `regmap_raw_read()` with the address, byte buffer, and length supplied by the SigmaDSP core. The transport fields are stored in the `struct sigmadsp` allocated by `devm_sigmadsp_init()`.

## Control Flow
A codec driver calls `devm_sigmadsp_init_regmap(dev, regmap, ops, firmware_name)`. The common SigmaDSP initializer loads and parses firmware. On success, this wrapper records the regmap as `control_data` and installs raw read/write callbacks. Later `sigmadsp_setup()` and ALSA control handlers invoke those callbacks through the generic core.

## Dependencies
The file depends on regmap, module export support, and `sigmadsp.h`. It relies on the caller's regmap configuration to provide correct register address width, value/raw semantics, locking, and bus access.

## Integration Points
This wrapper is suitable for codecs whose DSP memory can be accessed through a regmap already used by the codec driver. It integrates with `sigmadsp.c` by filling only the transport-specific fields.

## Risks
Raw regmap access bypasses normal value formatting expectations; the caller's regmap must be compatible with byte-buffer firmware writes. There is no additional validation of transfer size or address range here. Error behavior is entirely inherited from regmap.

## Test/Build Signals
Build signals are successful linkage against exported SigmaDSP core and regmap APIs. Runtime validation includes firmware block writes through `regmap_raw_write()`, readback control reads through `regmap_raw_read()`, and correct propagation of regmap failures to `sigmadsp_setup()` or ALSA control operations.

