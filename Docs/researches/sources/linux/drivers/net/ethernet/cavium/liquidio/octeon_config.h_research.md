# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_config.h

## Purpose
`octeon_config.h` defines LiquidIO device sizing and configuration structures for Octeon IQ/OQ queues, NIC interfaces, interrupt coalescing, BAR mappings, dispatch tables, and maximum device/VF counts. It is the configuration schema consumed by the core device, queue, PF, and VF code.

## Important APIs/Data Structures
- Global limits: `MAX_OCTEON_NICIF`, `MAX_OCTEON_DEVICES`, `MAX_OCTEON_LINKS`, `MAX_OCTEON_MULTICAST_ADDR`, and `MAX_POSSIBLE_VFS`.
- Chip queue limits and defaults for CN6xxx and CN23xx, including descriptor counts, queue counts, OQ buffer size, refill thresholds, and interrupt parameters.
- Accessor macros such as `CFG_GET_IQ_MAX_Q()`, `CFG_GET_OQ_REFILL_THRESHOLD()`, `CFG_GET_NUM_DEF_TX_DESCS()`, and NIC interface getters/setters.
- `enum lio_card_type` and card-name constants.
- `struct octeon_iq_config`, `struct octeon_oq_config`, `struct octeon_nic_if_config`, `struct octeon_misc_config`, and aggregate `struct octeon_config`.
- Dispatch and response-list constants: `MAX_RESPONSE_LISTS`, `OPCODE_MASK_BITS`, `OCTEON_OPCODE_MASK`, and `DISPATCH_LIST_SIZE`.
- `MAX_OCTEON_INSTR_QUEUES(oct)` and `MAX_OCTEON_OUTPUT_QUEUES(oct)` select max queue counts from chip identity.

## Control Flow
This header has no runtime control flow, but its macros guide initialization paths. `octeon_device.c` uses config getters to size default IQ/OQ rings, select max queues, and retrieve device configs. `octeon_droq.c` uses OQ config values for packet interrupt and refill behavior. Netdev setup code uses NIC interface and multicast limits.

## Dependencies
- Requires chip identification macros from `octeon_device.h` when using `MAX_OCTEON_*_QUEUES(oct)`.
- Included by `liquidio_common.h`, so its limits become broadly visible across the driver.

## Integration Points
- Default config objects referenced in `octeon_device.c` must conform to `struct octeon_config`.
- Queue creation and teardown loops rely on the max-queue macros matching the allocated `octeon_device` arrays.
- Firmware IF config and PF/VF ring allocation are constrained by CN23xx VF/PF constants such as `CN23XX_MAX_RINGS_PER_VF` and `CN23XX_MAX_VFS_PER_PF`.

## Risks
- The queue-limit macros use chip predicates; if a new chip ID is added without updating these macros, loops may use CN6xxx sizes incorrectly.
- Bitfield layout in config structures is endian-sensitive and can affect firmware or chip-specific setup code.
- Increasing maxima expands static arrays in `struct octeon_device` and related structures, affecting memory footprint.
- `MAX_OCTEON_OUTPUT_QUEUES(oct)` treats non-CN23xx-PF devices as CN6xxx, so VF max queue handling depends on separate path constraints.

## Test/Build Signals
- Build every LiquidIO object that includes `liquidio_common.h` after config changes.
- Queue initialization tests should verify descriptor counts, OQ buffer size, refill thresholds, and max queue loops for CN6xxx, CN23xx PF, and CN23xx VF.
- SR-IOV tests should verify VF count and rings-per-VF behavior against the CN23xx constants.
