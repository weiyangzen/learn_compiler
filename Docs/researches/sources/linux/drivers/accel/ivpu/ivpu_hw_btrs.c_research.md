# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_btrs.c

## Purpose
Implements the buttress hardware-control layer for IVPU: PLL/workpoint requests, D0i3 transitions, platform and tile-fuse discovery, telemetry access, DCT mailbox handling, interrupt masking/handling, and fault diagnosis.

## Important APIs/Data Structures
- Metadata init: `ivpu_hw_btrs_irqs_clear_with_0_mtl`, `ivpu_hw_btrs_freq_ratios_init`, `ivpu_hw_btrs_info_init`, and platform/tile-fuse helpers.
- Workpoint control: `wp_request_*`, `prepare_wp_request`, `ivpu_hw_btrs_wp_drive`, and PLL wait helpers.
- Low-power control: `ivpu_hw_btrs_d0i3_enable`, `ivpu_hw_btrs_d0i3_disable`, `ivpu_hw_btrs_wait_for_clock_res_own_ack`, and `ivpu_hw_btrs_ip_reset`.
- Runtime queries: `ivpu_hw_btrs_is_idle`, `ivpu_hw_btrs_wait_for_idle`, `ivpu_hw_btrs_dpu_max_freq_get`, `ivpu_hw_btrs_dpu_freq_get`, telemetry getters, and `ivpu_hw_btrs_platform_read`.
- IRQ and diagnosis: generation-specific IRQ handlers, interrupt mask controls, DCT mailbox request/status helpers, and failure diagnosis functions.
- `struct wp_request` is the internal payload used to issue workpoint changes.

## Control Flow
Key runtime flow is:
1. Read fuse-backed PLL limits and tile configuration, then clamp them against module-parameter overrides.
2. During power-up/down, prepare a workpoint request, send it through buttress mailboxes, and poll for sync, PLL lock, ready state, and CDYN deassert.
3. Drive D0i3 transitions by toggling generation-specific control registers and polling completion bits.
4. Service buttress interrupts by decoding ATS/UFI/CFI/IMR/SURV conditions, clearing the source, and triggering recovery or DCT work as needed.
5. Expose telemetry offsets/sizes and DCT request/status exchange to higher layers.

## Dependencies
- Uses unit helpers, IVPU driver/hardware/PM types, both buttress register maps, and the shared register IO macros.

## Integration Points
- `ivpu_hw.c` uses this file for most power-state sequencing and idle checks.
- Debugfs DCT and profiling controls ultimately reach this implementation.
- PM recovery is triggered from buttress IRQ error conditions.

## Risks
- Workpoint and D0i3 sequencing is timing-sensitive and hardware-generation dependent.
- Error-handling paths must clear source interrupts in the correct way; Meteor Lake even needs a hardware-specific clear-with-zero workaround.
- Diagnostic code for LNL appears to read the MTL interrupt-status register in `diagnose_failure_lnl`, which is a maintenance smell and possible bug source.

## Test/Build Signals
- Build signal is successful linkage with hardware-control callers.
- Runtime signals include successful frequency transitions, accurate frequency reporting, stable D0i3 behavior, valid telemetry reads, and correct recovery on buttress faults.
