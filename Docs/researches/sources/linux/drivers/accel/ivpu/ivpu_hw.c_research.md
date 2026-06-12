# Research: sources/linux/drivers/accel/ivpu/ivpu_hw.c

## Purpose
Implements the mid-level hardware orchestration layer that sits above buttress and host-IP register code: platform detection, workaround setup, timeout selection, address-range initialization, power up/down, firmware boot dispatch, profiling clock policy, IRQ dispatch, and ECC/MCA capability probing.

## Important APIs/Data Structures
- Initialization helpers: `platform_init`, `wa_init`, `timeouts_init`, `priority_bands_init`, and `memory_ranges_init`.
- Range utility: `ivpu_hw_range_init`.
- Power/boot flow: `ivpu_hw_power_up`, `ivpu_hw_reset`, `ivpu_hw_power_down`, `ivpu_hw_init`, and `ivpu_hw_boot_fw`.
- IRQ and profiling helpers: `ivpu_hw_profiling_freq_drive`, `ivpu_irq_handlers_init`, `ivpu_hw_irq_enable`, `ivpu_hw_irq_disable`, `ivpu_hw_irq_handler`.
- Capability probe: `ivpu_hw_uses_ecc_mca_signal`.

## Control Flow
The file defines the high-level hardware sequence:
1. `ivpu_hw_init` reads buttress metadata, derives PLL ratios, scheduler defaults, memory ranges, platform type, workarounds, and timeout values.
2. `ivpu_hw_power_up` optionally drives workpoint zero, exits D0i3, enables the target workpoint, configures host subsystem state, waits for clock ownership, enables power domain/AXI/top NoC, and applies LNL-specific setup.
3. `ivpu_hw_boot_fw` disables/overrides snoop behavior as needed, enables TBU MMU SSID validation, and boots the SoC CPU.
4. `ivpu_hw_irq_handler` disables global buttress interrupts, services buttress first, then host-IP interrupts if needed, re-enables global interrupts, and marks PM activity.
5. `ivpu_hw_power_down` records D0i3 timestamps, warns if not idle, resets the NPU, and enters D0i3.

## Dependencies
- Includes IVPU driver, hardware, buttress, and host-IP headers plus x86 MSR access and PM/fault-injection support.
- Delegates most direct register operations to `ivpu_hw_btrs.c` and `ivpu_hw_ip.c`.

## Integration Points
- Called from the driver probe/boot/shutdown paths in `ivpu_drv.c`.
- Exposes scheduler priority-band defaults that debugfs can inspect and edit.
- Feeds warm-boot timestamp data into firmware boot parameter setup.

## Risks
- This layer encodes ordering between multiple low-level subsystems; subtle reordering bugs can break bring-up or suspend/resume.
- Workaround initialization depends on PCI IDs, revisions, and test-mode flags, which makes the state matrix broad.
- The IRQ dispatcher assumes buttress-first handling is correct for pending conditions and idle detection.

## Test/Build Signals
- Build signal is broad because core bring-up depends on these symbols.
- Runtime signals include successful power-up, boot, power-down, interrupt delivery, and correct platform/timeout/workaround selection across hardware variants.
