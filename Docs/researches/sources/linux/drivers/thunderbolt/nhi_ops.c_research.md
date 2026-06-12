# Research: sources/linux/drivers/thunderbolt/nhi_ops.c

## Purpose

`nhi_ops.c` implements Ice Lake and later Intel NHI-specific operations. These controllers need force-power sequencing, firmware readiness polling, link-controller mailbox handshakes, and LTR programming around probe, suspend, resume, runtime PM, and shutdown.

## Important APIs and Data Structures

- Exports `const struct tb_nhi_ops icl_nhi_ops`.
- Internal helpers include `icl_nhi_force_power()`, `icl_nhi_lc_mailbox_cmd()`, `icl_nhi_lc_mailbox_cmd_complete()`, `icl_nhi_set_ltr()`, `icl_nhi_suspend()`, `icl_nhi_suspend_noirq()`, `icl_nhi_resume()`, and `icl_nhi_shutdown()`.
- Uses Ice Lake vendor-specific config registers from `nhi_regs.h`: `VS_CAP_9`, `VS_CAP_15`, `VS_CAP_16`, `VS_CAP_18`, `VS_CAP_19`, and `VS_CAP_22`.
- Uses `enum icl_lc_mailbox_cmd` for link-controller commands such as GO2SX and PREPARE_FOR_RESET.

## Control Flow

Initialization and resume call `icl_nhi_resume()`, which forces controller firmware power on, waits for the firmware-ready bit, and programs LTR using the maximum LTR value. Runtime suspend calls `icl_nhi_suspend()`, which skips force-power-down if a child switch is connected; otherwise, if the root switch is ICM-managed, it sends a prepare-for-reset LC mailbox command and waits for completion before clearing force power.

System suspend noirq uses `icl_nhi_suspend_noirq()`. If the platform is not suspending via firmware, it reuses runtime suspend logic. If firmware suspend is used and the root switch is ICM, it sends either wake-enabled or no-wake GO2SX commands based on the wakeup argument. Shutdown simply clears force power.

## Dependencies

- `nhi.h` for `struct tb_nhi_ops`.
- `nhi_regs.h` for vendor-specific PCI config register offsets and bitfields.
- `tb.h` for `struct tb`, switch helpers, and child device classification.
- Linux delay and suspend helpers for polling and firmware suspend detection.

## Integration Points

- Referenced by `nhi.c` PCI ID table via `driver_data` for Ice Lake, Tiger Lake, Alder/Raptor/Meteor/Lunar/Panther Lake style controllers and related IDs.
- Interacts with the root switch stored in the Thunderbolt domain to decide whether devices are connected and whether the switch is ICM-managed.
- Uses PCI config space instead of NHI MMIO, so it complements the generic ring and mailbox handling in `nhi.c`.

## Risks

- Force-power polling allows roughly 350 retries at about 3 ms each; timeout breaks probe/resume for these controllers.
- `icl_nhi_is_device_connected()` only detects child switches under the root switch, so correctness depends on domain device hierarchy state.
- LC mailbox commands must be cleared through `VS_CAP_19` even when no wait is requested; stale valid bits can confuse later commands.
- Suspend behavior differs for firmware-assisted suspend and software-managed suspend, increasing PM matrix complexity.

## Test and Build Signals

- Build must include these ops when NHI PCI IDs reference `icl_nhi_ops`.
- Probe/resume logs should not show firmware-ready timeout on supported Intel controllers.
- Suspend/resume tests should cover both no-device and connected-device states, with wake enabled and disabled.
- Runtime PM should successfully force power off when no device is connected and restore LTR after resume.
