# Research: sources/linux/drivers/counter/ftm-quaddec.c

## Purpose
This driver exposes the NXP/Freescale Flex Timer Module quadrature decoder as a generic Counter device. It supports one quadrature count channel with a configurable prescaler and a fixed quadrature-X4 interpretation.

## Important APIs/Data Structures
- `struct ftm_quaddec` stores the MMIO base, endianness flag, parent `platform_device`, and a mutex protecting write-protected register changes.
- `ftm_read()` and `ftm_write()` abstract little-endian versus big-endian register access.
- `ftm_quaddec_init()` programs the FTM block into quadrature-decoder mode.
- Counter callbacks are provided through `ftm_quaddec_cnt_ops`.
- Driver metadata is declared via static `counter_signal`, `counter_synapse`, `counter_count`, and `COUNTER_COMP_COUNT_ENUM("prescaler", ...)` tables.

## Control Flow
- `ftm_quaddec_probe()` allocates a managed Counter device, maps the MMIO resource, detects `big-endian` from DT, fills the generic Counter descriptors, initializes the mutex, programs hardware with `ftm_quaddec_init()`, registers a cleanup action that disables the decoder, and publishes the device with `devm_counter_add()`.
- Count reads return the `FTM_CNT` register; writes only accept `0`, because the driver models reset as the only safe write operation.
- Prescaler writes clear write protection, update `FTM_SC`, restore protection, and reset the counter because the hardware count becomes undefined after that change.
- `action_read()` and `function_read()` are constant because the driver only supports quadrature X4 with both edges active on both phase inputs.

## Dependencies
- Depends on the generic Counter core (`devm_counter_alloc`, `devm_counter_add`, `counter_priv`).
- Uses the FTM register definitions from `<linux/fsl/ftm.h>`.
- Integrates with OF/platform infrastructure and raw MMIO helpers.

## Integration Points
- Publishes two signals (`Phase A`, `Phase B`) and one count to the generic Counter sysfs/chrdev layers.
- The `prescaler` extension becomes a sysfs enum attribute via `counter-sysfs.c`.
- Imported `COUNTER` namespace indicates direct dependence on the generic Counter subsystem.

## Risks
- The driver does not validate prescaler values against anything beyond the enum list, so correctness assumes userspace only writes supported enum strings.
- Counter writes are intentionally restricted to reset-only semantics; userspace expecting arbitrary preload will get `-EINVAL`.
- Hardware state transitions require clearing and restoring write protection correctly; failures there would be hard to recover from.

## Test/Build Signals
- Built as a platform driver matched by `compatible = "fsl,ftm-quaddec"`.
- Successful build depends on FTM register definitions and the Counter subsystem.
- Runtime validation signals are successful probe, visible `prescaler` sysfs attribute, and readable count increments under quadrature input.
