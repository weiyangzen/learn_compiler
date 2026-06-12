# Research: sources/linux/drivers/counter/ti-eqep.c

## Purpose
This driver exposes the TI Enhanced Quadrature Encoder Pulse unit as a generic Counter device. It supports quadrature, pulse-direction, up-count, and down-count modes, along with position ceiling, enable, direction reporting, and interrupt-backed overflow/underflow/direction-change events.

## Important APIs/Data Structures
- `struct ti_eqep_cnt` stores separate 32-bit and 16-bit regmaps because the hardware register block is split by width and offset.
- `ti_eqep_function_read()/write()` translate `QDECCTL_QSRC` into generic Counter functions.
- `ti_eqep_action_read()` derives synapse behavior from the selected counting mode and `QDECCTL_XCR`.
- `ti_eqep_events_configure()` maps active generic watches onto `QEINT` bits.
- `ti_eqep_irq_handler()` maps `QFLG` bits to generic Counter events and clears them through `QCLR`.

## Control Flow
- `ti_eqep_probe()` maps the single MMIO resource twice with different regmap views, requests a threaded IRQ, enables runtime PM and the functional clock, fills the Counter metadata, and publishes the device with `counter_add()` rather than `devm_counter_add()`.
- Count reads/writes operate on `QPOSCNT` and validate writes against `QPOSMAX`.
- Enable writes toggle the `QEPCTL_PHEN` bit; ceiling writes program `QPOSMAX`; direction reads inspect `QEPSTS_QDF`.
- When userspace arms watches through the chrdev layer, `watch_validate()` only accepts overflow, underflow, and direction-change on channel 0, and `events_configure()` enables the corresponding `QEINT` bits.
- Remove explicitly calls `counter_unregister()` and then unwinds runtime PM, reflecting the non-devm registration choice.

## Dependencies
- Depends on regmap-over-MMIO, platform IRQs, runtime PM, clocks, and the generic Counter subsystem.
- OF matches `ti,am3352-eqep` and `ti,am62-eqep`.

## Integration Points
- Another strong event-driven Counter driver: it implements both `events_configure` and `watch_validate`, and emits events through `counter_push_event()`.
- The use of plain `counter_add()` instead of `devm_counter_add()` means lifecycle integration is manual on remove.
- Generic sysfs automatically exposes mode, enable, ceiling, and direction from the count extension metadata.

## Risks
- Probe enables runtime PM and then calls `counter_add()` directly; failures after PM enable require careful unwinding, and this file handles only the registration failure path explicitly.
- The threaded IRQ always returns `IRQ_HANDLED` after reading flags, so spurious-interrupt differentiation is minimal.
- Dual regmap views over one MMIO resource are correct for this hardware layout but add complexity compared with single-regmap drivers.

## Test/Build Signals
- Built as a platform driver named `ti-eqep-cnt`.
- Runtime signals include working function changes across four counting modes, a visible enable/ceiling/direction interface, and chrdev event delivery for overflow, underflow, and direction change.
- No standalone tests are present in the source.
