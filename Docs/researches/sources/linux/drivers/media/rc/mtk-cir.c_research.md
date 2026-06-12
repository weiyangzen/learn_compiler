# Research: sources/linux/drivers/media/rc/mtk-cir.c

## Purpose
Implements the MediaTek MT7622/MT7623 consumer IR receiver. It configures platform-specific register layouts and feeds captured pulse/space samples into the rc-core raw decoder pipeline.

## Important APIs/Data Structures
- `struct mtk_field_type` describes bitfield register, offset, and mask for sampling-period controls.
- `struct mtk_ir_data` carries SoC-specific register offsets, field descriptions, divisors, OK-count, and hardware period.
- `struct mtk_ir` stores device, rc-core handle, MMIO base, IRQ, clocks, and matched SoC data.
- `mtk_ir_irq()` reads 17 capture registers, extracts four 8-bit widths per register, alternates pulse/space events, appends a trailing space for truncated packets, and restarts the controller.
- `mtk_chk_period()` calculates the software-decoder sampling period from the bus clock and SoC divisor.

## Control Flow
- Probe obtains matched SoC data, clocks, MMIO, rc-core raw device, optional `linux,rc-map-name`, and IRQ.
- It enables clocks, disables the IR interrupt until setup is complete, registers the IRQ handler, programs software and hardware sample periods, sets deglitch count, enables IR/PWM, and enables interrupts.
- On interrupt, captured widths are converted to durations based on `MTK_IR_SAMPLE + 1`, pushed into rc-core, handled, then the controller and interrupt status are cleared.
- Remove disables the interrupt, waits for any active handler with `synchronize_irq()`, and disables both clocks.

## Dependencies
- Platform device and OF matching for `mediatek,mt7623-cir` and `mediatek,mt7622-cir`.
- Clock, reset-independent MMIO, IRQ, and rc-core raw IR APIs.
- Device-tree optional `linux,rc-map-name` property and host input metadata.

## Integration Points
- The raw event stream is decoded by rc-core software decoders and can be observed through LIRC.
- Per-SoC register/field tables keep the IRQ and probe logic common across MT7622 and MT7623.
- The default map is empty unless firmware supplies a board map name.

## Risks
- The hardware exposes at most 68 pulse/space bytes per interrupt; long frames are truncated and only a synthetic trailing space is added.
- Width zero after max-sample end indicates message completion; misinterpreting `MTK_IR_END()` can inject bogus samples.
- Clock-rate calculations affect decoding accuracy and are SoC-divisor dependent.
- Interrupt removal ordering is important because MMIO and clocks are shared with the IRQ handler.

## Test/Build Signals
- Build coverage requires the MediaTek CIR platform driver with rc-core enabled.
- Runtime validation should check probe on both compatibles, sample-period programming, NEC/RC5-style software decoding, overlong-frame behavior, and remove with active IRQ traffic.
- Useful hardware signals are decoded keypresses through rc-core plus debug prints of CHKDATA registers and calculated check period.
