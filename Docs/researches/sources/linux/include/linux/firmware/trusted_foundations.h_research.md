# Research: sources/linux/include/linux/firmware/trusted_foundations.h

## Purpose
This header exposes support hooks for NVIDIA/Tegra systems using the Trusted Foundations secure monitor. The monitor predates standard PSCI and uses platform-specific SMC calls for basic privileged operations such as secondary CPU setup and CPU power management.

## Important APIs/Data Structures
- `TF_PM_MODE_*` constants enumerate Trusted Foundations power-management modes.
- `struct trusted_foundations_platform_data` carries major and minor firmware version fields.
- With `CONFIG_TRUSTED_FOUNDATIONS`, the API includes `register_trusted_foundations()`, `of_register_trusted_foundations()`, and `trusted_foundations_registered()`.
- Without the config option, inline fallbacks degrade the system: print errors, optionally install a dummy L2X0 secure write hook, disable SMP startup, and force idle polling.

## Control Flow
Platform code either registers Trusted Foundations platform data directly or probes the device tree for `tlm,trusted-foundations`. If support is unavailable but the firmware node is present, the fallback path calls `register_trusted_foundations(NULL)` and disables features that require secure-monitor cooperation.

## Dependencies
The header includes printk, bug, Open Firmware, CPU, SMP, core types, and ARM outer-cache/L2X0 headers because the fallback path must alter boot-time CPU/cache behavior.

## Integration Points
It connects early platform firmware detection with CPU bring-up, CPU idle/PM, and L2 cache secure register access. Device tree compatibility is the primary discovery mechanism in the fallback path.

## Risks
Trusted Foundations calls do not follow PSCI or the normal SMC calling convention, so accidental substitution with generic firmware paths is unsafe. The disabled build path intentionally continues in degraded mode or disables SMP, which can surprise platforms that require full secure-monitor support.

## Test/Build Signals
Build signals include both `CONFIG_TRUSTED_FOUNDATIONS` and disabled configurations, plus ARM cache/SMP combinations. Runtime signals are registration state, boot logs describing degraded mode, secondary CPU availability, and CPU PM behavior.
