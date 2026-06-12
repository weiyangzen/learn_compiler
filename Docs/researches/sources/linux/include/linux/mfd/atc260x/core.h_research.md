# Research: sources/linux/include/linux/mfd/atc260x/core.h

## Purpose
This is the common ATC260x MFD core interface. It includes the supported chip-specific headers, defines chip and revision enums, declares the shared device state, and exposes core match/probe entry points.

## Important APIs/data structures
- `enum atc260x_type` enumerates ATC2603A, ATC2603C, and ATC2609A.
- `enum atc260x_ver` represents chip revisions A through H.
- `struct atc260x` stores parent device, regmap, regmap IRQ chip/data, optional custom regmap mutex, MFD cells, IRQ line, chip type/version/name, revision register, and initialization register list pointer.
- `atc260x_match_device()` fills variant-specific fields and regmap configuration.
- `atc260x_device_probe()` performs common MFD/IRQ/child registration for an already matched device.

## Control flow
Bus-specific drivers are expected to allocate/populate `struct atc260x`, call `atc260x_match_device()` to select chip data and adjust `regmap_config`, then call `atc260x_device_probe()` to register IRQ handling and child cells.

## Dependencies
The header includes the ATC2603C and ATC2609A chip definition headers and forward-declares `struct regmap_config`. It depends on regmap, regmap-irq, MFD cell infrastructure, mutexes, and the implementation that defines `struct atc260x_init_regs`.

## Integration points
I2C/SPI or other bus glue code uses the match/probe APIs. Child devices receive cells from `struct atc260x`. IRQ code uses `regmap_irq_chip` and `irq_data`, while regmap locking can be customized through `regmap_mutex`.

## Risks
`struct atc260x_init_regs` is only referenced as an incomplete type, so consumers must include the implementation-side definition where needed. Probe correctness depends on calling match before probe; otherwise cells, IRQ chip, and revision metadata may be unset. Because chip-specific headers are included unconditionally, symbol availability is broad and consumers must still gate behavior by `ic_type`.

## Test/build signals
Build all ATC260x bus glue and child drivers. Runtime signals include successful `atc260x_match_device()` per compatible, non-null cell/IRQ configuration after matching, correct chip revision read from `rev_reg`, and child devices registering under the parent.
