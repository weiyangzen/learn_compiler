# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq_local.h

## Purpose
Defines a local state snapshot for the ISP2401 input-system IRQ controller.

## Important APIs/Data Structures
Defines `isys_irqc_state_t` with `edge`, `mask`, `status`, `enable`, and `level_no` fields. The write-only clear register is intentionally not represented as readable state.

## Control Flow
No executable flow. State is filled by private IRQ helpers.

## Dependencies
Depends on `type_support.h` for `hrt_data`.

## Integration Points
Used by `isys_irq_private.h` state-get and dump functions.

## Risks
Any hardware register layout change requires updating this snapshot. Reading write-only clear is intentionally avoided.

## Test/Build Signals
Build validates `hrt_data`. Runtime signal is accurate IRQ state dumps during diagnostics.
