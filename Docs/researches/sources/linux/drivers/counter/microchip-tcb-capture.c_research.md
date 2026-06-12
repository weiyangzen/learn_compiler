# Research: sources/linux/drivers/counter/microchip-tcb-capture.c

## Purpose
This driver exposes a Microchip/Atmel Timer Counter Block capture channel as a generic Counter device, supporting simple incrementing mode, optional quadrature decoding, capture registers RA/RB, compare register RC, and multiple hardware-originated events.

## Important APIs/Data Structures
- `struct mchp_tc_data` stores SoC capability data, the shared regmap, current quadrature-mode state, number of channels, and channel IDs.
- Count function callbacks switch between `COUNTER_FUNCTION_INCREASE` and `COUNTER_FUNCTION_QUADRATURE_X4`.
- Capture data is modeled with `DEFINE_COUNTER_ARRAY_CAPTURE(mchp_tc_cnt_cap_array, 2)` for RA/RB.
- `mchp_tc_watch_validate()` constrains legal event/channel combinations for CV, RA, RB, and RC.
- `mchp_tc_isr()` maps hardware status bits to generic Counter events and channels.

## Control Flow
- `mchp_tc_probe()` matches the parent TCB type from the parent DT node, obtains the shared syscon regmap, parses one or two channel IDs from the child `reg` property, enables the corresponding clocks, configures default capture mode, optionally enables IRQ delivery, fills the generic Counter descriptors, and registers via `devm_counter_add()`.
- `function_write()` reprograms BMR/CMR/CCR registers to either plain capture mode or quadrature-decoder mode, validating that quadrature requires channels 0 and 1 on hardware that advertises `has_qdec`.
- `action_read()/write()` expose trigger-edge configuration in non-QDEC mode; in QDEC mode actions collapse to both edges.
- IRQ setup enables a fixed default mask and tears it down with a managed cleanup action.
- ISR reads `SR` and `IMR`, filters to enabled events, and emits `CHANGE_OF_STATE`, `CAPTURE`, `THRESHOLD`, or `OVERFLOW` events through `counter_push_event()`.

## Dependencies
- Depends on TCB register definitions in `<soc/at91/atmel_tcb.h>`, a syscon regmap from the parent, platform clocks, OF IRQ helpers, and the Counter event infrastructure.
- Imports the Counter UAPI definitions from `<uapi/linux/counter/microchip-tcb-capture.h>` for event channel numbering.

## Integration Points
- Integrates tightly with the generic Counter chrdev watches: `watch_validate()` and `counter_push_event()` are both implemented.
- Uses parent-node compatible data to specialize behavior for multiple TCB generations.
- Exposes capture array elements and compare register as Counter extensions that the sysfs layer publishes automatically.

## Risks
- Quadrature mode depends on specific channel numbering and hardware capability bits; invalid DT wiring yields `-EINVAL`.
- The driver uses a shared parent regmap, so coexistence with other TCB consumers depends on clean partitioning of channel usage.
- Several `regmap_read()` calls ignore return codes in simple paths, which assumes the backing register access is reliable once probe succeeds.

## Test/Build Signals
- Built as a platform driver matched by `compatible = "microchip,tcb-capture"`.
- Strong runtime signals are visible RA/RB capture attributes, compare support, and event delivery on capture/overflow/threshold conditions.
- Managed clock and IRQ cleanup paths indicate this driver is expected to survive probe/remove and deferred-probe scenarios cleanly.
