# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_aux.h

## Purpose

`intel_dp_aux.h` declares the small public interface for i915 DisplayPort AUX-channel support. It lets DP connector setup initialize and tear down AUX state, resolve the hardware AUX channel for an encoder, wake pending AUX transactions from IRQ context, pack bytes into the hardware data-register layout, and query the fast-wake AUX sync length.

## Important APIs and Data Structures

- `intel_dp_aux_init(struct intel_dp *intel_dp)` initializes the `drm_dp_aux` object, platform register callbacks, transfer callback, AUX name, QoS request, and DPCD probe policy.
- `intel_dp_aux_fini(struct intel_dp *intel_dp)` removes QoS state and frees the AUX name.
- `intel_dp_aux_ch(struct intel_encoder *encoder)` returns the chosen `enum aux_ch` from VBT or platform default, with duplicate-channel detection.
- `intel_dp_aux_irq_handler(struct intel_display *display)` wakes AUX waiters after an AUX interrupt.
- `intel_dp_aux_pack(const u8 *src, int src_bytes)` packs up to four bytes into the big-endian 32-bit format used by AUX data registers.
- `intel_dp_aux_fw_sync_len(struct intel_dp *intel_dp)` returns the fast-wake sync pulse length, including panel-specific quirk adjustment.

## Control Flow

The header itself is declarative. Digital-port setup resolves an AUX channel with `intel_dp_aux_ch()`, then DP connector initialization calls `intel_dp_aux_init()`. Once initialized, DRM DP helper calls route DPCD and I2C-over-AUX operations through the transfer callback installed by the implementation. AUX IRQ handling calls `intel_dp_aux_irq_handler()` to wake waiting transfers. Connector/encoder teardown eventually calls `intel_dp_aux_fini()`.

## Dependencies

The header includes `<linux/types.h>` for `u8`/`u32` and forward-declares `enum aux_ch`, `struct intel_display`, `struct intel_dp`, and `struct intel_encoder`. Concrete definitions are supplied by implementation files such as `intel_dp_aux.c`, `intel_dp.c`, and display type headers.

## Integration Points

- `intel_dp.c` uses this interface during connector initialization, teardown, DPCD probing setup, and DP/eDP capability access.
- DDI/digital-port setup uses `intel_dp_aux_ch()` to associate encoders with AUX hardware channels.
- The display IRQ layer calls `intel_dp_aux_irq_handler()` when AUX completion interrupts occur.
- Tests or low-level helpers can use `intel_dp_aux_pack()` to validate the data-register byte layout.

## Risks

The API is small but power- and hardware-sensitive behind the interface. Callers must initialize AUX before using `intel_dp->aux` for DPCD/EDID/CEC/PCON operations and must call `intel_dp_aux_fini()` after users are quiesced. `intel_dp_aux_ch()` returning `AUX_CH_NONE` must be handled by setup code, because duplicate or invalid AUX assignment makes the DP port unusable.

`intel_dp_aux_pack()` silently truncates above four bytes by design, matching hardware register granularity. Callers that expect longer packing must loop externally.

## Test and Build Signals

Build coverage should catch declaration mismatches with `intel_dp_aux.c` and callers in DP connector setup and IRQ code. Runtime signals include successful AUX registration, connector DDC/EDID probing, DPCD reads, AUX interrupt wakeups without timeouts, and correct behavior on platforms with VBT-provided AUX channels or shared-channel conflicts.
