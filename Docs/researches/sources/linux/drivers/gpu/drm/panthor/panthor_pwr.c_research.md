# Research: sources/linux/drivers/gpu/drm/panthor/panthor_pwr.c

## Purpose

`panthor_pwr.c` manages the Panthor PWR_CONTROL hardware block when present. It handles PWR interrupts, soft reset completion, domain power transitions, delegation/retraction of shader and tiler domains to/from the MCU, L2 power sequencing, and suspend/resume/unplug behavior for the PWR IRQ.

## Important APIs/Data Structures

- `struct panthor_pwr`: device-private PWR state containing a `panthor_irq`, a spinlock-protected pending request mask, and a wait queue used to wait for command completion interrupts.
- Public APIs: `panthor_pwr_init()`, `panthor_pwr_unplug()`, `panthor_pwr_reset_soft()`, `panthor_pwr_l2_power_off()`, `panthor_pwr_l2_power_on()`, `panthor_pwr_suspend()`, and `panthor_pwr_resume()`.
- Internal helpers: `panthor_pwr_reset()`, `panthor_pwr_domain_transition()`, `retract_domain()`, `delegate_domain()`, `panthor_pwr_delegate_domains()`, and `panthor_pwr_domain_force_off()`.
- Constants define timeout windows, interrupt masks, all-core masks, and reset/transition policy.

## Control Flow

Initialization checks `panthor_hw_has_pwr_ctrl()`. If the block exists, it allocates `struct panthor_pwr`, initializes the request lock and wait queue, fetches the `"gpu"` IRQ, and requests a PWR IRQ handler with `PWR_INTERRUPTS_MASK`.

The IRQ handler clears reported PWR interrupts, logs invalid/not-allowed commands, removes matching bits from `pending_reqs`, and wakes waiters. Soft reset sets `PWR_IRQ_RESET_COMPLETED` pending under the spinlock, clears stale completion, writes a reset command, and waits up to `PWR_RESET_TIMEOUT_MS`.

Power transitions first wait for existing transitions to drain using domain-specific `*_PWRTRANS` registers, check whether the target state is already reached in the `*_READY` register, issue a `PWR_COMMAND_DEF()` command with a core mask, and poll until the ready mask matches. L2 power-on powers up L2 and delegates shader/tiler domains to the MCU. L2 power-off retracts and powers off tiler and shader first, then powers off L2. Delegation is not allowed for L2; shader delegation may request the RTU subdomain when ray traversal is present.

Suspend/resume only suspend/resume the PWR IRQ. Unplug suspends the IRQ and wakes any reset waiters by clearing `pending_reqs`.

## Dependencies

The file depends on Panthor register definitions for `PWR_*` and GPU feature bits, Panthor device and hardware helpers, Panthor IRQ wrapper macros, Linux polling/waitqueue APIs, platform IRQ lookup, and DRM logging/managed allocation.

## Integration Points

PWR is integrated with GPU reset through `panthor_pwr_reset_soft()`, with firmware/MCU power policy through domain delegation, and with global driver PM through suspend/resume hooks. It uses `ptdev->gpu_info` masks for L2 presence and feature detection, and it writes the same GPU register aperture as other Panthor subsystems.

## Risks

The major risks are missed completion IRQs around reset waits, incorrect domain ordering during L2 power-off, race conditions between IRQ handling and command submission, and hardware hangs during transition polling. Delegation failures can leave domains under host control, while power-off failures can leave a retracted domain powered. Timeout values are hardware-policy sensitive and should be validated on supported SoCs.

## Test/Build Signals

Build signals require `CONFIG_DRM_PANTHOR` and hardware variants with and without PWR control. Runtime signals include successful soft reset completion, L2 power-on/off on devices with PWR_CONTROL, correct behavior when `PWR_STATUS_ALLOW_*` bits reject commands, IRQ wakeup of reset waiters, suspend/resume IRQ masking, and debug logs from forced timeout or invalid-command paths.
