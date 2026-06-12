# Research: sources/linux/drivers/clk/ingenic/pm.c

## Purpose
This file supplies a tiny shared suspend/resume helper for Ingenic CGU drivers. Its only job is to toggle the CGU low-power-mode bit in the `LCR` register during system suspend and resume, then expose that logic through a reusable syscore registration function.

## Important APIs and data structures
- `ingenic_cgu_pm_suspend()` sets `LCR_LOW_POWER_MODE`.
- `ingenic_cgu_pm_resume()` clears `LCR_LOW_POWER_MODE`.
- `ingenic_cgu_pm_ops` and `ingenic_cgu_pm` wrap those callbacks for syscore registration.
- `ingenic_cgu_register_syscore(struct ingenic_cgu *cgu)` captures `cgu->base` and registers the syscore handler when `CONFIG_PM_SLEEP` is enabled.

## Control flow
- SoC-specific CGU init code calls `ingenic_cgu_register_syscore()` after successful clock registration.
- The helper records the CGU base pointer and registers one global syscore handler.
- On suspend, the syscore hook reads `CGU_REG_LCR`, sets the low-power bit, and writes it back.
- On resume, it clears the same bit.

## Dependencies
- Shared `struct ingenic_cgu` definition from `cgu.h`.
- Linux syscore suspend/resume infrastructure.
- MMIO helpers and `CONFIG_PM_SLEEP`.

## Integration points
- Used by nearly all SoC-specific Ingenic CGU files in this work item.
- Encapsulates PM policy so each SoC file does not duplicate the same LCR handling.

## Risks
- It stores a single global `ingenic_cgu_base`, so the design assumes one active CGU PM context rather than multiple independent instances.
- The helper is intentionally minimal and only touches one bit; if a future SoC needs deeper save/restore, this abstraction may be insufficient.

## Test/build signals
- Build signal is link success when `INGENIC_CGU_COMMON` is enabled.
- Runtime signal is clean suspend/resume with no clock-controller regressions attributable to missing low-power-mode transitions.
- There are no local selftests; the behavior is validated only through system suspend coverage.
