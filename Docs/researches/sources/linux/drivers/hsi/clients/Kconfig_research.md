# Research: sources/linux/drivers/hsi/clients/Kconfig

## Purpose
This Kconfig file defines HSI client driver options for Nokia modem support, CMT speech protocol support, SSI protocol support, and a generic HSI/SSI character interface.

## Important APIs/Data Structures
- `config NOKIA_MODEM` builds the Nokia N900/N9/N950 modem HSI client driver.
- `config CMT_SPEECH` builds the CMT speech protocol misc character driver.
- `config SSI_PROTOCOL` builds the SSI protocol, also described as McSAAB.
- `config HSI_CHAR` builds a generic HSI/SSI character driver.

## Control Flow
There is no runtime flow. Configuration dependencies determine which client drivers are visible and buildable, and whether they build in or as modules.

## Dependencies
- `NOKIA_MODEM` depends on `HSI`, `SSI_PROTOCOL`, and `CMT_SPEECH`.
- `CMT_SPEECH` depends on `HSI` and `SSI_PROTOCOL`.
- `SSI_PROTOCOL` depends on `HSI`, `PHONET`, and `OMAP_SSI`.
- `HSI_CHAR` depends on `HSI`.

## Integration Points
- `drivers/hsi/clients/Makefile` maps these symbols to `nokia-modem.o`, `cmt_speech.o`, `ssi_protocol.o`, and `hsi_char.o`.
- `NOKIA_MODEM` expects the SSI protocol and CMT speech clients to be available because the Nokia modem driver creates those child HSI clients.
- `SSI_PROTOCOL` links HSI to PHONET and OMAP SSI controller support.

## Risks
- The Nokia modem option is tightly coupled to both SSI protocol and CMT speech; partial configurations intentionally cannot build it.
- The `SSI_PROTOCOL` dependency on `OMAP_SSI` limits the protocol to systems with that controller support enabled.
- Help text names module outputs; mismatches with the Makefile would confuse users and automated configuration checks.

## Test/Build Signals
- Configuration coverage should verify that `NOKIA_MODEM` appears only when `HSI`, `SSI_PROTOCOL`, and `CMT_SPEECH` are enabled.
- Module builds should produce `cmt_speech`, `hsi_char`, `nokia-modem`, and `ssi_protocol` when their symbols are selected.
